# Bug: 发送图片消息后,输入框永久卡死(phase 停在 "submitting")— settleSubmit 中读取 undefined 的 'kind'

**Issue title (英文,方便国际维护者):**
`Bug: after sending an image message the composer permanently freezes (phase stuck at "submitting") — uncaught TypeError reading 'kind' in settleSubmit`

---

## 环境 / Environment

| 项 | 值 |
|---|---|
| 安装包 | `@deepseek-ai/dsh` |
| 版本 | `0.1.1-rc.2` |
| 系统 | Windows 11 |
| 浏览器 | Chrome / Edge(桌面端) |
| 模型 | `deepseek-v4-flash-vision-exp`(`inputModalities: [text,image]`, `imagePixelBudget: 4194304`, `imageMaxBytes: 5242880`) |

## 复现步骤 / Steps to reproduce

1. 打开 DSH Web(本机 `http://127.0.0.1:3080`)。
2. 在输入框**拖入一张图片**(或 `Ctrl+V` 粘贴图片),再输入文字。
3. 按 **Enter** 发送。
4. 发送完成后,**输入框永久变成只读**——不能打字、不能粘贴、回车无效;**刷新页面才能恢复**。

> 只发文字一切正常;一旦带图片发送,必现卡死。拖拽和粘贴两条路径都卡。

## 实际 vs 预期

- **实际**:输入框卡死,当前会话无法继续,只能刷新。
- **预期**:发送完成后输入框恢复,可继续输入。

## 浏览器控制台报错

```
Uncaught (in promise) TypeError: Cannot read properties of undefined (reading 'kind')
    at ... dsh-client-ui-conversation/lib/client.js:1366:18
```

## 根因分析(已定位)

`SessionInputShell.settleSubmit()` 中:

```js
settleSubmit(attempt, pending, imageIds = []) {
  pending.then((outcome) => {
    ...
    if (outcome.kind === "success" && imageIds.length > 0) {   // ← outcome 为 undefined 时抛错
      ...
    }
    this.run(this.core.dispatch({ type: "submit-settled", ... }));
  }, (error) => { ... });
}
```

1. 发送带图片消息时,`defaultSink` resolve 出的 `outcome` 为 `undefined`;
2. 代码直接访问 `outcome.kind` → 抛出未捕获的 TypeError;
3. 该 `.then` **只有第二个 onRejected 参数,没有 `.catch`**,于是这个异常变成 unhandled rejection;
4. 因此"解锁信号" `submit-settled` **永远没有派发**;
5. 输入状态机 phase 停留在 `submitting`;`InputBar` 里 `machineBusy = phase === "adjudicating" || phase === "submitting"` → `textarea readOnly = true` → 输入框永久禁用。

> 对照:`beginSubmit()` 里同一模式**有** `if (outcome === void 0 || this.dead(attempt)) return;` 守卫,而 `settleSubmit()` **缺了这个守卫**。

## 建议修复

在 `settleSubmit` 的 `pending.then` 中对 `outcome` 判空,或给整条链路补 `.catch`,保证 `submit-settled` 总会被派发:

```js
settleSubmit(attempt, pending, imageIds = []) {
  pending.then((outcome) => {
    if (outcome === void 0 || outcome === null) {
      // 直接派发 submit-settled,避免 phase 卡死在 submitting
      this.run(this.core.dispatch({
        type: "submit-settled", attempt, ok: false,
        message: "发送结果未确认,输入框已解锁"
      }));
      return;
    }
    if (outcome.kind === "success" && imageIds.length > 0) { ... }
    this.run(this.core.dispatch({ type: "submit-settled", attempt, ok: outcome.kind === "success", outcome }));
  }, (error) => { ... }).catch((error) => {
    // 兜底:确保任何异常都不会让输入框永久锁死
  });
}
```

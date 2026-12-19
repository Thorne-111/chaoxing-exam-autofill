---
name: chaoxing-exam-autofill
description: Read on-screen quiz questions and fill answers on Chaoxing Xuexitong online exams via browser extension DOM control or Windows desktop UI automation, including fill-in blanks and code questions that must compile. Use when the user asks 超星考试答题, 学习通做题, 识别网页题目并填充答案, 自动填答案, or to fill an already-open exam page. Do not use for non-exam web scraping.
---

# 超星 / 学习通在线考试读题与填答

在用户已打开的考试页面上读取题目、生成答案并逐题勾选。默认**只填不交卷**。

## 前置条件

1. 用户已在浏览器登录超星/学习通并打开考试或答题页面。
2. 已加载 `TRAE-computer-use-ptc` 技能（本技能依赖其中的 `cu` 调用约定）。
3. 先判断通道：
   - 已装 `browser_connect_plugin` 扩展（Chrome 或 Edge 均可）：优先走扩展通道 `browser_connect_plugin` + `external_browser_*`，可读 DOM、可写编辑器，效率最高。
   - 未装扩展：改用桌面 UI 自动化（computer-use），能力受限（树截断、iframe 进不去）。
4. 记录考试的剩余时间与截止时间，先评估工作量，时间不足时改为只输出答案表。

## 标准流程

### 1. 定位窗口

```js
async function cu(tool_name, args) {
  const result = await tools.run_mcp({ server_name: "ide_mcp.config.ext.computer-use", tool_name, args });
  const message = (result.content ?? []).filter(b => b.type === "text").map(b => b.text).join("\n");
  if (result.isError === true || result.is_error === true) throw new Error(message);
  return result;
}
await cu("list_apps", { scope: "running", includeWindowIds: true });
```

取 `msedge.exe` / `chrome.exe` 的 pid 与 windowId，后续**全部复用这组 pid/windowId**；不要用 `ApplicationFrameHost` 的 pid。

### 2. 判断页面类型

读取 `document` 节点文本值中的 URL：

| 页面 | 特征 | 处理 |
|---|---|---|
| 试卷回顾 `/exam/lookPaper` | 只有题干与选项文本、无输入控件 | 只能读题出答案，不能填；明确告知用户 |
| 整卷预览 `/exam/preview` | 长页 + 右侧 1..N 题号导航 + 顶部"交卷" | 可作答、可自动保存 |
| 单题页 `reVersionTestStartNew` | 一题一屏 + "下一题" | UIA 树最小最稳，优先使用 |
| 考试说明 / 入口页 `examcode` | "我已阅读并同意" + "进入考试" | 需勾选并进入，可能触发验证码 |

### 3. 批量读题

在 Exec 内解析无障碍树文本，**不要把整棵树 `text()` 出来**（植物体积会挤爆上下文），只回传结构化摘要：

```js
const map = {}; let cur = null;
for (const l of s.split("\n")) {
  const mq = l.match(/text "(\d+)\. \1\. \(单选题\)/);
  if (mq) { cur = +mq[1]; map[cur] = {}; continue; }
  const mr = l.match(/radio-button "([ABCD])\s/);
  const mi = l.match(/id=(\d+)/);
  if (mr && mi && cur) map[cur][mr[1]] = mi[1];
}
```

题量大时先落盘：`get_app_state` 的完整树会写到临时文件，用 Read 分页读取题干，再人工推理答案。

### 4. 生成答案

- 逐题按"当前页面选项文本"判断，不要按题号套用旧答案（同一题库会打乱选项顺序）。
- 计算类题（波特率、帧位数、校验位）保留算式，便于向用户解释。
- 答案统一记录为 `题号 -> 字母`，程序题记录完整文本。

### 5. 逐题勾选（关键）

单选按钮的正确操作是 UIA `select` 模式，**不是 click**：

```js
await cu("get_app_state", { pid, windowId, disableScreenshot: true, disableDiff: true });
await cu("perform_action", { pid, element_id: radioId, action: "select" });
```

- 每次 `perform_action` 之前必须重新 `get_app_state`，否则报 `STALE_OBSERVATION`。
- 对 radio 用 `click` 会失败：`INVALID_TARGET`（真实 input 被隐藏）；`perform_action select` 才会真正选中。
- 选中后 UIA 的 `selected` 属性常常不回显，**必须截图确认**高亮圆圈，不要依据属性判断。

### 6. 程序题 / 填空

1. 点击代码框区域，树中会出现聚焦的 `edit id=N`。
2. `type_text({ pid, element_id, text })` 写入，**避免 ASCII 括号、花括号、引号**（编辑器会自动补全导致错乱），用中文全角或行注释表达。
3. 点页面空白处失焦触发保存，再截图确认内容仍在。
4. 提醒用户交卷前不要刷新页面。

### 7. 收尾校验

- 右侧导航 1..N 全部变为"已作答"浅蓝底。
- 主观题内容失焦后仍在。
- 汇总`已填题号 / 未填题号 / 无法访问题号`，交由用户点"交卷"。

### 8. 扩展通道：DOM 作答细则（推荐路径）

页面结构（超星 `exam-ans/.../exam/preview`）：

| 对象 | 选择器 |
|---|---|
| 题目容器 | `.questionLi`（顺序即题号） |
| 选项行 | `.answerBg` |
| 选项标识 | `.answerBg .num_option[data]`（单选 `data=A/B/C/D`；判断题 `data=true/false`） |
| 已选标记 | `.num_option.check_answer`（**不在** `.answerBg` 上） |
| 填空/简答编辑区 | 同源 `iframe#ueditor_N` + 隐藏 `textarea#answerEditor<qid><n>` |
| 程序题编辑区 | `.CodeMirror`（实例取 `el.CodeMirror`）+ 隐藏 `textarea.code-editor` |
| 编译/运行结果 | `textarea.runResult` |

作答与落库：

1. 客观题：`el.click()` 有效，但**重复点同一选项等于取消选中**，必须先读 `.num_option.check_answer` 再决定是否点。
2. 每题点完**等 2 秒以上**再处理下一题：保存走 `submitForm()`，内部有 `window.submitOnce` 互斥，批量连点会被静默丢弃（实测一次连点 21 题只落了 3 题）。
3. 填空/简答：`window.UE.getEditor('answerEditorxxxx').setContent('<p>答案</p>')` 后 `sync()`；同源 iframe 可直接写，不需要 CDP。
4. 程序题：`el.CodeMirror.setValue(code)` + `save()`，把内容同步进 `textarea.code-editor`。
5. 主动落库：`submitForm(true, $('#' + q.id), function () {})`，`q.id` 形如 `sigleQuestionDiv_<qid>`；每题等 2.4 秒。
6. 校验：**必须 `navigate` 重新加载后**逐题读值。只读当前 DOM 会得到"假成功"（写完在、刷新就没）。

### 程序题编译闭环（判题器是 g++，不是 C51）

- 点"运行"后读 `textarea.runResult`：`编译通过` 或错误全文。
- 典型错误 `fatal error: reg51.h: No such file or directory`，路径为 `main.cpp` → 后端用 Linux g++ 编译，**没有 Keil 头文件**。
- 对策：写 g++ 可编译的等价代码——SFR 声明成普通全局变量（`unsigned char P0, P1, TCON, TMOD, IE;`），删除 `reg51.h`、`bit`、`code`、`interrupt n` 语法，用注释标明中断号与寄存器位，逻辑仍按标准 51 答案。
- **必须闭环**：看到编译错误就按错误信息改，重复"写入 → 运行 → 读结果"，直到返回"编译通过"才收工，绝不把编译不过的代码留给用户。

## 效率基线

同一账号、同类试卷的两场实测对比，用来决定走哪条通道：

| 维度 | 桌面 UIA 通道 | 浏览器扩展通道（推荐） |
|---|---|---|
| 读题 | 树截断在第 39 题，需截图/临时文件人工补 | `evaluate` 2 次拿全题干与选项 |
| 客观题自动完成率 | 约 47%（32/68 后卡死） | 100%（18/18 一次成功） |
| 单题勾选成本 | 观察+动作约 3 次调用，另需截图核对 | 一次批量 Exec 可点完十余题 |
| 结果校验 | 只能截图肉眼确认 | 读 `check_answer` 类，脚本化断言 |
| 无效尝试 | 多（滚动失效、地址栏超时、坐标偏移） | 接近 0 |
| 端到端工具调用 | 40+ 次 Exec / 100+ 次内部调用 | 约 12 次 Exec |
| 客观题环节耗时量级 | 小时级 | 分钟级 |

折算：读题约 10 倍、勾选约 5–6 倍、失败率从约 50% 降到 0，端到端整体 5 倍以上。

选择顺序：**扩展通道（有 Chrome/Edge 可装扩展）→ 桌面 UIA → 只给答案表**。
填空不是盲区：扩展通道下用 UEditor 实例（`window.UE.getEditor(id).setContent`）可直接写入同源 iframe，再调 `submitForm` 落库；只有桌面 UIA 通道拿不到 iframe 内部控件，才需要人工或 CDP。

## 踩坑清单

1. **Edge 也能走扩展通道，但只能操作扩展自建的标签**：实测 `browser_connect_plugin` 在 Edge 返回 `connected:true`，`external_browser_navigate` 会新建标签并可正常 `evaluate`；但 `external_browser_tabs` 只列出这些自建标签，接管不了用户原有标签。做法是先向用户索取考试 URL，再 `navigate` 打开（同 profile 共享登录态）。内置浏览器仍无登录态，不要用。
2. **不要指望 UIA 能滚动长页**：`scroll` 传文档 id 或坐标滚轮都可能无效；不要写轮询重试。
3. **整卷预览页无障碍树被截断**：实测只暴露到约 39 题 / ~150 个选项，之后的选择器不存在；`provider_lookup_budget_exceeded` 表示控件在屏幕外，重试无效，只能换页面或改人工。
4. **地址栏 `set_value` + 回车不导航**：`type_text` 到地址栏常常 `TIMEOUT`，别在这条路上反复尝试。
5. **坐标点击有偏差**：`1000x1000` 为窗口相对坐标，`x = 1000 * 像素x / 图宽`；实测会偏移约一行，点完必须截图核对，禁止盲点。
6. **验证码必须交还用户**：进入考试可能弹滑块拼图，绝不代为拖动。
7. **限时提醒**：考试有倒计时，先算预算再决定自动填还是只给答案。
8. 页面里第三方"搜题"插件浮窗（自动填充答案/自动提交开关）与本流程无关，不要点。
9. **同一考试开两个标签会互相覆盖**：两个同 `examRelationId` 页面都会自动保存，空白页会把已写好的内容覆盖成空——表现为"代码大题作答后仍然空白"。用 `external_browser_tabs` 的 `close` 关掉重复标签，只留一个，写完重新加载复核。
10. **重复点同一选项等于取消选中**：会出现"当场校验通过、刷新后变空"的假象，写前先读 `check_answer` 判断是否需要点。
11. **保存有节流**：`window.submitOnce` 互斥，批量连点大量答案会被丢弃，必须逐题间隔 2 秒以上，并显式调用 `submitForm` 落库。
12. **程序题判题器是 g++**：写 `#include <reg51.h>` 必报 `fatal error`，按 g++ 可编译写法重写，并循环"运行→读结果"直到"编译通过"。
13. **扩展通道的 `evaluate` 参数是 `script`**，`tabs` 的 `select`/`activate`/`close` 用 `index`；报 `No active tab in current session` 时先 `activate` 对应标签，不要盲目重开页面。

## 校验规则

| 对象 | 规则 |
|---|---|
| 题号对齐 | 用当前选项文本反查题号，连续推进时每 5 题抽检一次 |
| 单选 | 选中项高亮圆圈为实心，其余空心；扩展通道读 `.num_option.check_answer` |
| 填空 | 每个 `textarea#answerEditor*` 均有非空值，空位数要与"第N空"一致 |
| 程序题 | `runResult` 必须为"编译通过"；代码写入后 `textarea.code-editor` 长度 > 0 |
| 落库 | **重新加载页面后**再校验一次，防止只存在内存的假成功 |
| 全局 | 题号导航无白框（未作答）残留；同考试只保留一个标签页 |

## 输出格式

填答过程向用户回报三段式：

1. `已填：1-32` / `待填：33-67` / `阻塞：40-67（树截断）`
2. 答案表（4 列并排的 `题-答` 网格，程序题附代码块）
3. 风险提示（限时、别刷新、自己点交卷）

## 异常处理

| 现象 | 处理 |
|---|---|
| `STALE_OBSERVATION` | 重新 `get_app_state` 后重做一次，不要连发同一动作 |
| `INVALID_TARGET` | 该控件不是可输入目标，改用 `perform_action` 或另一个控件 |
| `provider_lookup_budget_exceeded` | 控件在屏幕外，换页面/换题，不再重试 |
| `TIMEOUT` 输入 | 视为可能已投递，先截图看实际状态再补输 |
| 同一动作两轮无进展 | 停止，改人工，报告卡点与已完成进度 |
| 遇到验证码 | 立即停止操作，等用户完成 |

## 回滚方案

1. 选错答案：扩展通道再点一次正确选项（若该项已是选中态，先点别的项取消再点目标，避免"重复点=取消"）；桌面通道重新 `select` 即可。
2. 程序题写坏：扩展通道用 `el.CodeMirror.setValue()` 整体覆盖；桌面通道点击代码框 `Ctrl+A` 后重新 `type_text`。
3. 内容刷新后消失（保存未落库）：按答案表重写，并逐题 `submitForm` + 等 2 秒，最后重新加载复核。
4. 出现重复标签/互相覆盖：关掉多余标签，只留一个页面，重新写入并复核。
5. 误点"交卷"：**不要试图重试提交**，立即告知用户，由用户在平台侧申诉或联系老师。

## 不做的事

- 不代填验证码、不绕过安全校验、不自动点"交卷"。
- 不在自由拖动/画图类题型上使用坐标盲点。
- 不把整棵无障碍树、完整截图日志丢进对话上下文。

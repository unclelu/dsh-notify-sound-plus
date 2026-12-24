# 吸收上游三项更新 —— 设计文档

- 状态：已实施（改动并入单个提交，立于基线 `57200f2` 之上；后续对抗审查 F1-F7 的修复
  amend 入同一提交）。回退口径：整批回退该单个提交，不再按任务拆分粒度回退（见 §7）
- 日期：2026-12-24
- 来源：上游 `SciF-Lin/dsh-notify-sound-plus` 的 `791bc8c`《适配 DSH 0.3：设置行迁入通知分组；轮询不再丢事件；新增测试通知》
- 分叉基线：共同祖先 `5ed0680`；本地 `main` = `57200f2`；本地领先 6、落后 1
- 本地落点：`client/client.js`（三项全在这里）；`lib/index.js` 零改动
- 修订记录：2026-12-25，独立评审（A1-A5/S1-S7）后逐项回代码核实再修订，
  核实结论已并入 §3/§4/§6/§7/§10 对应处（§4 的冲突清单系合并预演实测）
- 修订记录：2026-12-25，实施完成；对抗审查 F1-F7 已修复（声音签名断言、轮询筛选上界与
  超前补条、版本解析严格化、空标题防串话与测试按钮隔离/防连点、CONTRACT 与 e2e 探针同步）

> 本文档只规划「吸收哪三项、怎么改、怎么测」。不整包合并上游；不回退本地在
> 0.3.0-rc.1 / rc.2 / rc.4 / 0.4.0-alpha.1 上已做的适配与加固（`engines.dsh`
>、`approval/decided`、`effectivePolicy` 的 never 加固、e2e 鉴权）——这些本地
> 已有，上游那一份没有 `engines.dsh`：整文件覆盖会直接丢掉它，cherry-pick
> 则须解 4 文件冲突且解错侧同样会丢（§4 有合并预演实测）。故选逐项移植。

---

## 1. 背景与目标

上游在与本地分叉后只新增了一个提交 `791bc8c`，其中有三项对用户可见的改进
值得吸收，本地目前都没有：

1. **设置行迁入「通知」分组**：DSH 0.3.0 起通用设置按分组卡片渲染，通知类
   设置归入新设的「通知」分组，且该分组只在有插件贡献设置行时才出现。本地
   现在硬编码旧槽位 `settings.general.item`，设置行落在“常规”组，与新分组
   规范不符；旧槽位在新版宿主上的渲染展示取决于宿主实现（本地未留 0.4 宿主
   上旧槽位渲染的探针记录），迁移的目标是落位正确并消除这份不确定性。
2. **轮询不再丢事件**：本地轮询每 900ms 拉一次 `/state`，但只处理“最新一条”
   通知。两次轮询之间（900ms 窗口内）产生的中间通知会被后一条覆盖、静默丢
   弃——声音和系统通知都收不到。宿主侧其实已经把完整队列放在 `outbox` 里
   （见 §3.2），只是客户端没有消费它。
3. **系统通知「测试」按钮**：系统通知默认关闭（`settings.system.enabled`
   默认 `false`），用户打开开关后也无从判断到底有没有生效，只能干等任务完
   成。加一个一键试发，让权限/系统设置问题立刻可见。

目标：把这三项以最小侵入方式移植进来——只动客户端的消费与渲染逻辑，不动
宿主判定逻辑、不动 `/state` 协议、不改任何默认开关。

## 2. 非目标

- 不合并上游分支、不 cherry-pick `791bc8c`（理由见 §4 方案比较）。
- 不改 `lib/index.js` 的 `resolveSound` / `resolveNotify` 及 never 策略加固。
- 不改 `/state` 协议与 `outbox` 结构（宿主已在响应里下发 `outbox`，见
  `lib/index.js` 的 state 路由，limit 24 条）。
- 不向两个槽位同时注册设置行（会重复出现两行）；按版本二选一。
- 不改系统通知的默认开关状态、不改它只弹 done/question/approval 三类的规则。
- 不改音量、静音、“前台运行时不提醒”等既有行为。

## 3. 详细设计

### 3.1 项一：设置行槽位按版本选择

现状：`client/client.js` 的 `apply()` 里写死

```js
ctx.slots.inject('settings.general.item', function () {
  return ctx.slots.register({ name: 'settings.general.item', ... }, SoundRow)
})
```

新设计：在工厂作用域新增两个常量与一个纯选择函数，`apply()` 改为用函数
结果注册（对上游实现等价移植，语义不变）：

```js
var NOTIFY_GROUP_SLOT = 'settings.general.group.notifications.item'
var LEGACY_ROW_SLOT   = 'settings.general.item'

function settingsRowSlot() { /* 读 window.__DSH_BOOT__.release.version，规则见下表 */ }
```

选择规则（版本取自页面注入的 `__DSH_BOOT__.release.version`；先按 `-` 切掉
预发布后缀，再按 `.` 拆数字段）：

| `__DSH_BOOT__` 情形 | 选中槽位 |
|---|---|
| 版本主段 > 0（任何 1.x、2.x…） | 通知分组槽位 |
| `0.3.0`、`0.3.0-rc.1`、`0.4.0-alpha.1` 等 0.3+ | 通知分组槽位 |
| `0.2.x` 及更早 | legacy 槽位 `settings.general.item` |
| 读不到 boot、版本非字符串、段不足 2 段、主段或次段解析为 NaN | legacy 槽位（保底，见下） |

判定只看主、次两段（与上游 `settingsRowSlot()` 逐字一致），第三段不校验：
`0.3.x` 这类写法次段仍为 3，选通知分组；`garbage` 拆不出两段数字，走 legacy。

保底理由：读不到版本时按旧版处理——注册到 legacy 槽位即保持与现状完全一致
的行为（现状本身就是写死 legacy 且本地在用），不会引入新的消失风险；最坏
情况只是落位停留在“常规”组。口径说明：本文不声称“已在 0.4 宿主上验证 legacy
仍渲染”——仓库内没有此结论的探针留痕，此前讨论中的相关说法作废，以本段为准。

注册处只改两行：先 `var rowSlot = settingsRowSlot()`，再用 `rowSlot` 同时作
`inject` 参数与注册的 `name`。`id`（仍为 `PLUGIN_ID`）、`order: 12`、组件
`SoundRow` 不变。文件头注释同步补一句版本适配说明（与上游同口径即可；现有
ui-primitives 可选依赖警告段保留不动，不照抄上游连带删改其余注释的那一版）。

### 3.2 项二：轮询消费整个 outbox（不丢中间事件）

现状：`poll()`（`client/client.js` 约 576 行起）拉到 `/state` 后只看顶层的
`sound` / `notify` / `kind`（即宿主 `last` 那一条），然后把 `lastSeq` 推到
`seq`。这意味着同一轮询间隔内产生的较早通知永远不会被处理。

宿主侧地基已经现成：`lib/index.js` 的 `notify()` 每条通知都递增 `seq` 并压入
`outbox`（上限 `OUTBOX_LIMIT = 24`，超限裁掉最旧），`/state` 响应里已下发
`outbox` 数组与顶层 `seq`。**本项不需要动宿主。**

新算法（只替换 `poll()` 中“seq 推进后取最新一条”那一段；primed 首轮对齐
水位的逻辑保持原样——刷新页面不重播旧通知，这条不能动）：

1. 记住旧水位 `lastSeen = state.lastSeq`，立即把 `state.lastSeq = seq`。
   （先推进、后消费：通知是尽力而为，处理中抛错也不重试，避免卡死水位。）
2. 从 `st.outbox` 里挑出 `lastSeen < item.seq <= seq` 的条目，按 `seq` 升序
   排列为 `fresh`。条目不是对象或 `seq` 不是数字的跳过。
3. 若 `fresh` 为空——`outbox` 缺失/为空，或其中没有任何条目的 `seq` 落在
   `(lastSeen, seq]` 内——回退为 `fresh = [st]`，保证老行为不退化。（注意：
   `outbox` 按上限 24 保留最新条，裁剪只会丢中间条、最新一条必在队列内，
   故“被裁剪”不会单独触发本回退；实际触发情形主要是老宿主不下发 `outbox`。）
4. 用 `fresh` 的最后一条更新 `state.lastTitle / lastSession / lastKind`
   （供无条目的历史兼容路径使用，见 §3.3）。
5. **声音**：在 `fresh` 里找最后一条 `sound` 存在且不为 `'none'` 的条目，
   只 `play()` 这一条。多条声音叠在一起只会是噪音，且 `play()` 内部的
   “前台不提示”判断保持不变。
6. **系统通知**：逐条遍历 `fresh`，`notify === true` 且有 `kind` 的全部发
   出 `notifySystem(one.kind, false, one)`（第三参带条目自身信息）。

边界与取舍：

- `outbox` 上限 24 条：若 900ms 内产生了超过 24 条通知，最旧的仍可能被裁剪
  丢失——这是宿主队列的既有上限，本项不改；实际触发概率极低，接受。
- 同 kind 同会话的多条通知 tag 相同（`PLUGIN_ID:kind:session`），在系统通知
  中心会被浏览器按 tag 聚合/覆盖——与现状顺序轮询下的行为一致，本项接受，
  不改 tag 策略；不同会话 tag 不同，互不覆盖。
- `seq <= state.lastSeq` 的早退判断不变，重复轮询不会重播同一批条目。
- 混合新老宿主：老宿主若根本不下发 `outbox`，步骤 3 的回退保证行为与现状
  一致。

### 3.3 项二的配套：notifySystem 按条传信息

现状：`notifySystem(kind, force)` 里通知正文的会话前缀取自全局的
`state.lastTitle`、tag 取自 `state.lastSession`。轮询逐条补发后全局值永远是
最新一条的，会串话（甲会话的通知挂乙会话的名字）。

新设计：签名改为 `notifySystem(kind, force, item)`，`item` 为可选的通知
条目（测试按钮等既有调用仍可不传）：

- 会话标题：`item` 存在且 `item.title != null` 时用 `String(item.title || '')`，
  否则回落 `state.lastTitle`。注意用 `!= null` 而非真值判断：条目标题为
  空串时应**不带任何前缀**，而不是借用上一条的标题（防串话）。
- tag：`PLUGIN_ID + ':' + kind + ':' + sessionText`，`sessionText` 同理优先
  取 `item.session`（同 kind 同会话由 tag 自动聚合，不同会话互不覆盖）。
- 其余逻辑（不支持通知时返回 `false`、权限未授予静默返回、`force` 时 4 秒
  后自动关闭、点击回焦并关闭）保持一字不变。

### 3.4 项三：系统通知行增加「测试」按钮

现状：设置面板“系统通知”一节的 `SettingRow` 里只有一个总开关（约 1058 行
起）。开关打开时顺手申请权限，但用户无法确认真的能弹出来。

新设计：在同一行 `SettingRow` 里、总开关**旁边**加一个复用现有样式类
`dshns-btn` 的按钮，文案「测试」，`title` 为「发送一条测试系统通知」
（对上游实现等价移植）。点击流程：

```
点击测试
  ├─ permission() === 'granted' ──→ 直接试发
  └─ 否则 ──→ 先 requestPermission()（须在用户手势内调用，否则浏览器拒绝）
              → 试发
```

试发动作即 `rt.notifySystem('done', true)`（`force` 语义：成功弹出后 4 秒
自收；权限仍必须已授予——被拒时 `notifySystem` 返回 `false`）。面板消息区
（既有 `setMsg` 机制）反馈结果，文案定稿：

- 成功：「已发送一条测试系统通知」
- 失败：「发不出系统通知：请检查浏览器 / 系统的通知权限」

设计决定（我的判断，可改）：测试按钮**不受系统通知总开关影响**，与既有
“试听”按钮同理——试听不看模式开关，测试也不看，它要诊断的正是权限这条链
路本身。代价是用户关着开关点测试也能弹出（title 文案已说明它是测试）；这与
上游行为一致——上游按钮回调只查 `rt.permission()`，不查总开关。关着开关点
测试时，若权限仍为 `default`，会先在点击手势内弹出浏览器权限申请（合规路
径）；授予后直接试发；拒绝后此后点击只给失败文案，不反复骚扰。

## 4. 方案比较

| 方案 | 做法 | 取舍 | 结论 |
|---|---|---|---|
| A. 逐项移植（本文档） | 只把三项客户端逻辑抄进本地现有代码，逐项配测试 | 改动面最小（一个文件）、每项可独立回退；需要人工对齐上下文 | **采用** |
| B. cherry-pick `791bc8c` | `git cherry-pick` 后手工解冲突 | 合并预演实测（`git merge-tree --write-tree --name-only main upstream/main`，2026-12-25 复跑）：恰 4 文件冲突——`lib/index.js`、`package.json`、`scripts/verify-e2e.ps1`、`test/host.test.js`；`client/client.js` 自动合并。冲突全落在本地已加固区域（never 加固、e2e 鉴权、host 测试扩充、package 描述行双方同改）。`package.json` 冲突块内本地的 `engines.dsh ^0.4.0-alpha.1` 与版本号 `2.2.0` 实际都能保留（预演结果已核对），丢失只会发生在解冲突时误取上游侧 | 不采用：要逐文件判断取舍、回归面大，收益与 A 相同且无法独立回退单项 |
| C. 合并上游分支 | merge `upstream/main` | 同 B 的 4 文件冲突外还要维护分叉合并历史，且两分支外溢内容大多与本地适配重复或落后 | 不采用 |

## 5. 接口变化汇总

| 位置 | 变化 | 兼容性 |
|---|---|---|
| `settingsRowSlot()` | 新增内部函数，返回槽位名字符串 | 纯增量 |
| `apply()` 设置行注册 | 槽位改为运行时二选一 | 0.3+ 落位变化；旧版不变；读不到版本保底旧槽位 |
| `poll()` | 改为消费 `outbox` 中新条目 | `/state` 响应字段不变；无 outbox 时回退老行为 |
| `notifySystem(kind, force, item)` | 新增可选第三参 | 既有两参调用行为不变 |

对外协议（宿主 `/state`、设置读写、静音接口）零变化；宿主侧 `lib/index.js`
零改动，所以 `test/host.test.js` 不需要改动。

## 6. 测试计划

测试基建沿用 `test/client-contract.test.js`（vm 假浏览器环境：假 React、假
`slots` 注册表、假 `Notification`、可编程的 cordis 代理守门等）。新用例清单：

**项一（槽位选择）**

- 现有断言保持绿：harness 默认不设 `__DSH_BOOT__`，故默认仍选 legacy，
  `injectCalls` 恰为 `['conversation.input.left', 'settings.general.item']`
  这一条不用改（先决条件，写进实现时也须保持）。
- harness 改造：`setupRow()` 现按写死的 legacy 槽位名捕获设置行组件（约 935
  行），须改为捕获 `apply` 实际注入的设置行槽位（把期望槽位名参数化带入），
  否则选到通知分组的用例找不到组件；默认无 boot 时仍捕获 legacy。
- 新增参数化用例：给 harness 增加注入 boot 版本的能力（在 `load()` 前把
  `win.__DSH_BOOT__ = { release: { version } }` 设好），分别断言
  `0.3.0` / `0.3.0-rc.1` / `0.4.0-alpha.1` / `1.2.3` → 通知分组槽位；
  `0.2.9` → legacy；`release` 缺失 / 版本非字符串 / 版本是 `garbage` →
  legacy；且都不抛错。

**项二（轮询不丢事件）**

- 现有 harness 还不具备触发轮询的条件，须先扩展 harness（推荐第一种）：
  (a) 假 `setInterval`（约 133 行）直接丢弃回调，而 `poll` 未从 runtime 导出
  （`client.js` 625-645 行返回表无 `poll`），轮询只能经 `start()` 内的
  `setInterval(poll, POLL_MS)` 触发——改为捕获回调并暴露手动 `tick()`；
  (b) 或给假 `fetch` 做按 URL 分发/响应队列，让 `/state` 在 primed 首轮之后
  返回预置批次（仍需要 (a) 的 tick 或等价入口来重复触发 `poll`）。
  不采用“二次调用 `rt.start()` 隐式再 poll 一次”的做法（`client.js:608`）：
  它依赖实现细节且语义含混。扩展完成后验收以断言为准：
- 一次轮询返回 3 条 fresh（seq 依次 +1/+2/+3，`notify` 分别为 true/true/
  false 或类似组合）：断言系统通知恰按 `notify` 为 true 的条目逐条发出，
  且每条的 tag/body 分别带本条的 session/title（甲乙两会话不串话）。
- 声音：3 条里有声的只播**最后一条有声的**。观察手段注意两个坑：① `poll`
  直调闭包内的 `play()`（`client.js:599`），在测试里替换 `rt.play`（现有面板
  试听用例的手法，`test:701`）对轮询路径无效，不能用它计数；② 一次 `play()`
  的振荡器 start 次数等于该音色的音符数（`default:done` 三音，
  `client.js:114-118`；`default:question` 两音，120-122），不是 1。用假
  `AudioContext` 的振荡器 start 计数、取 tick 前后差值，并按最新有声条所选
  内置音色的音符数设预期（不要用自定义音频，那走 `Audio` 元素、不产生振荡
  器）；须能区分“只播最后有声条”与“逐条播”。
- 中间条带 `sound: 'none'` / `notify: false` 时不产生对应输出。
- 回归：`outbox` 缺失时回退顶层 `st` 的老行为（只处理最新一条）；primed
  首轮不重播旧条目；`seq` 未推进时不重复处理。

**配套（notifySystem 三参）**

- 传 `item`：标题前缀与 tag 用 item 自己的 title/session；`item.title`
  为空串时不带前缀（不得借用 `state.lastTitle`）。
- 不传 `item`：既有“已授权能弹出 / 未授权不弹 / 四类标题互异”等用例
  保持绿。

**项三（测试按钮）**

- 面板“系统通知”行渲染出「测试」按钮（按 `title` 含“测试系统通知”定位）。
- 权限来源注意：按钮判定走 `rt.permission()` 实时读 `Notification.permission`
  （`client.js:400-402`），与面板状态里的 `notifyPermission`（`client.js:963`
  附近）是两条信息源。用例须用 makeEnv 的 `permission`/`requestDenied` 选项
  （或直接 stub `rt.permission`）设定权限；`setupRow({ notifyPermission })`
  只影响权限文案展示、不决定按钮行为——总开关既有用例用前者，不要照抄到按钮。
- 权限已授予时点击：新增 1 条 `done` 通知，面板消息为成功文案。
- 权限为 `default` 时点击：先走 `requestPermission` 再弹出。
- 权限被拒（harness 的 `requestDenied`）时点击：不弹出，面板消息为失败
  文案；且只在本次点击时申请，不反复弹权限框。

**全量回归**：`node --test test/client-contract.test.js test/host.test.js`
两文件全绿。`host.test.js` 预期零改动。

## 7. 版本号

我的判断：本次是用户可见的功能新增（测试按钮）+ 行为修正（槽位分组、轮询
补发），定为 minor 升级 `2.2.0 → 2.3.0`，在实现收尾时同步改两处并有既有
测试守门（“client 暴露的版本号必须与 package.json 一致”）：

补硬理由：`2.2.0` 这个号本地与上游已各自占用（双方都从 `2.1.0` 独立升到
`2.2.0`、内容不同），再发 `2.2.0` 必然同号异物；升 `2.3.0` 同时避开撞号、
符合新增用户可见功能的语义版本惯例。

- `package.json` 的 `version`
- `client/client.js` 中 `window.__DSH_NOTIFY__.version`（现值 `'2.2.0'`）

`engines.dsh` 保持 `^0.4.0-alpha.1` 不动（这是本地相对上游的关键差异）。

## 8. 实施任务分解

按依赖与风险拆成 4 个可独立评审、独立回退的任务；每项遵循 TDD：先写失败
测试 → 实现 → 测试通过 → 独立提交。

1. **任务一：设置行槽位按版本选择**（§3.1）——改 `client/client.js`；
   新增槽位参数化测试。提交信息建议：`吸收上游（一）：设置行按版本迁入通知分组`
2. **任务二：轮询消费 outbox + notifySystem 三参**（§3.2、§3.3）——改
   `client/client.js` 的 `poll` / `notifySystem`；harness 扩展假 fetch；
   新增轮询与三参测试。提交信息建议：`吸收上游（二）：轮询消费 outbox 不再丢事件`
3. **任务三：系统通知测试按钮**（§3.4）——改面板渲染；新增按钮行为测试。
   提交信息建议：`吸收上游（三）：系统通知行新增测试按钮`
4. **任务四：收尾**——版本号 2.3.0（两处）；同步两处既有说明口径：
   `README.md` 系统通知小节（约 103-105 行）补测试按钮一句；`CONTRACT.md`
   系统通知条目（约 118 行，现口径为“只有总开关”）改为“总开关 + 测试按钮”
   并注明测试不受总开关影响；全量
   `node --test` 回归；更新本设计文档状态行。

每项实现完成后只能做静态验证。活体验证（在真实 DSH 里看设置行落位、点
测试按钮、观察多会话补发）必须由用户本人重启 DSH（见仓库 `AGENTS.md`
硬性规矩：Agent 禁止重启），重启后按探针路径复查；未重启前不声称活体
通过。

## 9. 验收标准

- [ ] `node --test test/client-contract.test.js test/host.test.js` 全绿，
      其中既有断言（两槽位形状、primed 不重播、四类通知标题等）不回归。
- [ ] §6 中槽位参数化、轮询逐条、三参防串话、测试按钮四组新断言齐备。
- [ ] `lib/index.js` 与 `/state` 协议零改动（`git diff` 核对）。
- [ ] 用户重启 DSH 后可目视确认：声音设置行位于「通知」分组、测试按钮
      能弹出系统通知。
- [ ] 项二活体重现路径（可选但推荐）：重启后用宿主自检路由
      `POST …/dsh-notify/ping?kind=done`（`lib/index.js:819-840`，按当次鉴权
      方式调用）连发数条制造密集 seq，观察中间条声音/通知是否补发不丢——比
      等真实对话自然连发更可控。

## 10. 审查焦点（最容易出问题处）

1. **版本探测缺失/畸形**：`__DSH_BOOT__` 不存在或版本不可解析时不得抛错，
   必须回落 legacy（设置行消失是本项要避免的最坏结果）。
2. **多条补发的会话不串话**：逐条通知须用各条自己的 title/session；空
   title 条目不得借用 `lastTitle` 老值（`!= null` 判断是关键）。
3. **声音只响一次且响对**：`fresh` 内多条有声时只播最后一条有声的；
   全为 `'none'` 时一次不播。
4. **水位推进与重复播放**：`seq` 未推进不重播；`outbox` 被 24 条上限裁掉中
   间条时，被裁掉的中间条会丢（宿主既有上限，接受），但最新一条必在队列内
   并会被处理（不在 `fresh` 为空的回退触发范围内，见 §3.2 步骤 3）；水位必
   须先推进（§3.2 步骤 1），处理抛错不卡死水位。
5. **权限骚扰**：测试按钮只能在点击手势里申请权限；未授权时轮询路径继续
   静默，不得因逐条补发而反复弹窗索权。

## 11. 风险与回退

- 风险主要在轮询改动（行为面变宽）与槽位选择（依赖宿主注入的 boot 版本
  字段名，未来宿主若改名则恒走回落——体验降级，不丢功能）。
- 三项主体改动落在 `client/client.js` 与其测试文件
  `test/client-contract.test.js` 内、按任务分三个独立提交；收尾提交另涉版本
  号两处（`package.json` + `client.js` 内嵌版本）与 README/CONTRACT 同步。
  任一项出问题可单独 `git revert` 对应提交，不影响其余两项与本地既有适配。

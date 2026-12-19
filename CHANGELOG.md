## 1.5.25 — 2026-12-19

文档：插件市场首图改用面板演示 GIF；README 中英双语顶部加入同一演示（issue #4 多语言界面展示）

- **市场首图**：`screenshots.json` 首位改为 `docs/images/panel-demo.gif`（面板演示录屏），其后保留 `ball-and-panel.png`、`settings-ballnav.png` 两张静态图；卡片只显示前 3 张，故首图即演示动图。
- **README**：`README.md` 与 `README-zh.md` 顶部（标题简介之后）插入同一 GIF 演示，中文在前、英文在后，与市场首图一致。
- **资源**：GIF 随包发布（`files` 白名单已含 `docs/images/**`），体积约 22 MB，未做压缩（按用户要求原样保留）。
- 无代码改动，`lib/` 与 `locale/` 与 1.5.24 逐字节一致。

## 1.5.24 — 2026-12-19

界面：修复「随机颜色」等渐变强调按钮未选中时左右边缘出现反色光条（issue #4 多语言界面观感）

- **现象**：外语界面下「Color aleatorio / Случайный цвет」等蓝→绿渐变按钮，鼠标悬停（选中）时四周是均匀的蓝色描边、观感正常；未悬停时左侧边缘多出一条亮绿竖线、右侧边缘多出一条亮蓝竖线，上下边缘也偏亮，像一圈奇怪的光条。
- **根因**：皮肤层给 `.dsh-fe-btn-accent` 写的 `background:linear-gradient(135deg,var(--stA),var(--stD))!important` 是 `background` 简写，会把 `background-origin` 重置为默认的 `padding-box`、`background-clip` 为 `border-box`。渐变图像只按内边距盒（按钮宽高各减 2px 边框）铺一张，再以默认 `repeat` 平铺到边框盒——1px 边框处露出的不是本侧渐变，而是相邻平铺瓦片的另一头：左边框取到瓦片最右端的绿色、右边框取到下一张瓦片最左端的蓝色；半透明的 1px 边框（`rgba(255,255,255,.09)`）再叠一层提亮，就形成左右反色光条。悬停时 `border-color` 变为不透明强调蓝，把边框处盖住，所以选中态反而正常。
- **修复**：两处渐变强调按钮规则（皮肤层 `#dsh-fe-panel .dsh-fe-btn-accent` 与工具条 `.dsh-fe-toolbar .dsh-fe-btn-accent`）在渐变后补 `background-origin:border-box` 与 `background-repeat:no-repeat`，让渐变按整个边框盒尺寸绘制、与圆角边框对齐，不再平铺出相邻瓦片。只改背景绘制方式，不改颜色、尺寸、圆角、间距、文字与任何布局；中文/英文/俄文等全部语言、全部皮肤同时生效。
- **验证**：无头 Edge 2× 像素密度复现修复前现象（官方深色皮肤 ru：左边框 `#38C675` 绿 / 右边框 `#6393F7` 蓝，与内部蓝→绿相反）；修复后左边框 `#6195F4` 亮蓝、右边框 `#3AC47A` 亮绿，与内部同侧渐变连续，上下边框为同侧渐变的半透明提亮；悬停态仍为均匀蓝色描边。

## 1.5.23 — 2026-12-19

界面：语言下拉展开列表明暗可读；悬浮球随语言切换「字」↔「Aa」（issue #4 多语言体验补丁）

- **语言下拉看不清的根因**：此前只给 `<select>` 设了半透明深底浅字，Windows 下原生 `<option>` 弹层并不继承 —— 弹成白底、字是浅灰，几乎不可读。现为下拉显式配齐明暗两套 option 令牌：暗色 `--fe-opt-bg:#1c2029` / `--fe-opt-fg:#eef1f6` / 选中 `--fe-opt-sel:#2f4f86` / `--fe-opt-sel-fg:#ffffff`；浅色主题（`data-fe-tone=light`）白底 `#ffffff`、深字 `#1f2329`、选中 `#dbe7ff` / `#0b1b33`。
- **原生弹层跟随主题**：`#dsh-fe-panel .dsh-fe-lang-sel` 加 `color-scheme:dark`，浅色主题下为 `light`；`option` 显式设 `background-color` / `color` / `font-family:var(--fe-font)` / `font-size:var(--fe-fs-sm)` / 字重 500，`option:checked` 用高亮底 + 对比字 + 字重 600。8 种语言选项在任何主题下都清晰可读。
- **悬浮球随语言换字**：新增 `ballGlyph()` —— 中文（zh）显示「字」，其余 8 种语言显示拉丁字母标识「Aa」。`syncLangAttr()` 同步写入 `textContent` 与 `data-fe-glyph="cjk|latin"`，覆盖首次构建、手选语言重建面板、跟随系统语言变化三条路径；选回中文即恢复「字」。
- **「Aa」也居中**：`#dsh-fe-toggle[data-fe-glyph=latin]` 使用 `'Segoe UI','Helvetica Neue',Arial,system-ui,sans-serif`、13px、字重 800、`letter-spacing:-.2px`、`line-height:1`；容器仍是 34×34 圆球，居中方式不变，hover 仍只缩放 1.08。中文「字」保持原 11px 样式。
- **中文布局零改动**：1.5.22 的基线/覆盖规则未动，本次只新增 option 配色、color-scheme 与悬浮球字形规则。
- 测试：jsdom 加载真实 `client.js`（`dom11.js`）—— 初始 zh 球为「字」`data-fe-glyph=cjk` 11px/800；手选 en → 「Aa」`latin` 13px、面板 `data-fe-lang=en`、标题英文；选回 zh → 「字」；选 ja → 「Aa」且标题日文；样式文本含明暗 option 令牌、`color-scheme`、`option:checked` 规则。Edge 渲染快照（测试专用绝对定位）目视：zh 白球深色「字」居中，en「Aa」加粗居中，无溢出。

## 1.5.22 — 2026-12-19

界面：中文恢复 v1.5.16 原布局；折行（自动拐行）只对非中文语言生效（issue #4 布局回归修复）

- **中文（zh）走原布局基线**：面板按钮、头部、工具栏、颜色行、随机/出厂按钮、主题块、卡片按钮、框选条全部还原为 v1.5.16 的规则（固定高度 `var(--fe-h-md)`、`flex:1 1 0`、`nowrap`、头部动作区不换行），中文界面与 1.5.16 逐条一致。
- **折行只给非中文**：1.5.21 的长词折行规则整体搬到 `panelCss()` 末尾的专属覆盖块，选择器一律带 `:not([data-fe-lang=zh])`（面板）+ `:not([data-fe-lang=zh])`（框选条），特异性高于基线，只在当前语言不是中文时命中；俄语/德语/葡萄牙语等长词语言照旧自动拐行，不会溢出面板。
- **语言属性写入 DOM**：新增 `syncLangAttr()`，在面板构建挂载后、`updateLangTexts()` 刷新时、框选条创建时把当前生效语言写入 `#dsh-fe-panel[data-fe-lang]` / `#dsh-fe-pickbar[data-fe-lang]`；手选语言重建面板、系统语言变化时属性随之更新，CSS 即时切换布局。
- 窄宽媒体查询（≤340px）同样只对非中文生效：`@media (max-width:340px){#dsh-fe-panel:not([data-fe-lang=zh]) .dsh-fe-header-actions{…}}`。
- 测试：jsdom 加载真实 `client.js` 对 zh / en / ru / ja 四种语言取计算样式 —— zh 下 `.dsh-fe-u-rand` 为 `flex-basis:0px; height:var(--fe-h-md); white-space:nowrap`、工具栏按钮 `flex-basis:92px`、头部按钮 `flex-grow:0`；en/ru/ja 下均为 `flex-basis:auto; height:auto; white-space:normal; overflow-wrap:anywhere`、工具栏 `flex-basis:auto`，四语 `data-fe-lang` 与当前语言一致。

## 1.5.21 — 2026-12-19

交互：面板内恢复语言下拉，手选即整块刷新并本地记住；按钮/头部在窄宽下自动拐行（issue #4 最终形态）

- 面板头部（更新按钮左侧）恢复一个**语言下拉**：第一项「跟随系统」，其后 8 种语言用各自母语名显示（中文 / English / Русский / 日本語 / Español / Français / Deutsch / Português）。
- **手选即生效**：选中后立刻 `rebuildPanelForLang()` 整块重建面板（标题/副标题/卡片/指南/框选条/皮肤菜单/主题下拉一起换新，原展开状态保留），并写入 `localStorage` 的 `dsh-font-enhancer-lang`；下次启动直接沿用。选回「跟随系统」即清掉本地选择、重新跟随 DSH 系统语言。
- 优先级：**手选 > DSH 系统语言**（`ctx.locale` 快照 / `__DSH_LOCALE__` 桥 / `<html lang>` / `navigator`）；手选后不再被系统语言覆盖，未手选（默认）仍实时跟随。
- 8 语字典各补 3 个新键（`lang.title` / `lang.auto` / `lang.hint`），共 280 键，键序一致。
- 修两处硬编码中文：`feMarkInstalledFonts` 里的「✅ 已安装 / ⬇ 一键安装」改为走 `T("font.installed")` / `T("font.oneClick")`（英文等语言下不再残留中文）。
- 补 `locale/ru.json`（meta.title / meta.description，俄语），locale 目录凑齐 8 种语言。
- **按钮自动拐行**：面板按钮基线改 `white-space:normal; overflow-wrap:anywhere; word-break:break-word` + `min-height:var(--fe-h-md)`（高度随内容涨），`.dsh-fe-toolbar button`、`.dsh-fe-u-colorow`（`flex-wrap:wrap`）、`.dsh-fe-u-mini-lb`、`.dsh-fe-themeblock button`、`.dsh-fe-cf-item button`、`.dsh-fe-u-rand`、框选条按钮与 `#dsh-fe-pickbar` 一并放开折行；长词（俄语/德语/葡萄牙语）不再被挤出面板。
- 头部在窄宽（<340px）让动作区（更新/皮肤/收起图标 + 语言下拉）整体换到第二行（`flex-wrap:wrap` + `@media (max-width:340px)`），标题不被挤。
- 测试：jsdom 真实加载 `client.js` 跑过 8 语渲染、手选→切换→持久化→跟随系统回归（系统 zh 下手选 en，再把系统切 ru 仍为 en；选回 auto 后系统切 ja 面板变 フォント DIY）。

## 1.5.20 — 2026-12-19

交互：语言只跟随 DSH 系统设置，面板里不再放第二个语言开关（issue #4 最终形态）

- 面板**只读**宿主语言：`ctx.locale` 快照 / `__DSH_LOCALE__` 桥 / `<html lang>` / `navigator`，不再提供面板内语言下拉、不再写 localStorage 覆盖（启动时顺手清掉 1.5.18/1.5.19 留下的旧选择，避免被钉死）。用户在 设置 → 通用 → 语言 改一次，面板跟着换。
- 头部原来放语言下拉的位置改成一个**只读徽标**（ZH / EN / RU / … / AUTO），不是按钮、点了没反应，只告诉你当前用的是哪份语言。
- 宿主切语言时**整块重建**面板 DOM（并保持原来的展开状态），卡片/指南/框选条/皮肤菜单/主题下拉全部一起换新；原先只刷静态标题，其余仍是旧语言。
- 修掉一个现存 bug：语言变化后宿主真正触发的回调是 `onHostLangChange`，但订阅里包的是另一个名字，等于切语言根本不重绘。现在订阅回调直接进 `onHostLangChange`。
- 按钮基线改弹性 + 可换行（`white-space:normal; overflow-wrap:anywhere`），德/葡长词不再被 `nowrap` 挤出面板；头部图标按钮仍固定方形。
## 1.5.19 — 2026-12-19

功能：多语言操作面板对齐 DSH 官方 8 种内置语言，并接入官方 locale 服务（issue #4 收尾）

- 面板 UI 文案由 3 语言扩到 **8 语言**：中文 / English / Русский / 日本語 / Español / Français / Deutsch / Português，与 `@deepseek-ai/dsh-client-locale` 的 8 个内置 locale id（zh / en / ru / ja / es / fr / de / pt）一一对应，每份字典 277 键、键序一致。
- 按官方规范接入 `ctx.locale` 服务：`ctx.locale.getSnapshot().active` 作为首选语言来源，`ctx.locale.subscribe()` + `ctx.on("locale/change")` 监听宿主切语言；退订函数挂在 `ctx.effect` 上随插件生命周期清理。旧的 `window.__DSH_LOCALE__` 桥与 `<html lang>` MutationObserver 保留为兜底。**只读不写**：不调用 `setLocale`，面板语言绝不回写宿主设置。
- 语言下拉选项改由 `LANGS` 表生成（跟随系统 + 8 语言短标签），新增语言无需再改 HTML 字符串。
- 新增 `locale/ja.json`、`locale/es.json`、`locale/fr.json`、`locale/de.json`、`locale/pt.json`，与 zh/en/ru 一起提供 8 语言 `meta.title` + `meta.description`（插件市场/设置页显示）。
- `package.json` 的 `files` 已有 `locale/*.json` 通配，新增语言随包自动发布。

## 1.5.18 — 2026-12-19

修复：面板语言与 DSH 系统设置语言真正联动（issue #4 追问「不是和系统设置的语言联动吗」）

- 语言来源优先级改为：**面板下拉显式选择 > DSH 系统语言 > 浏览器语言 > 中文**。1.5.17 首次安装时读的是 `navigator.language`，中文系统下永远回落中文，看起来像「没跟系统联动」。
- DSH 系统语言取自 `@deepseek-ai/dsh-client-locale` 同步的 `<html lang>`（设置 → 通用 → 语言写入 `profiles/<profile>/cordis.patch.yml` 的 `locale.preference`）；桌面端若有 `window.__DSH_LOCALE__` 桥则优先用它，实时性更好。
- 新增实时跟随：`MutationObserver` 监听 `<html lang>`、`__DSH_LOCALE__.onChange` 监听宿主切换，宿主改语言后面板文案（标题/副标题/按钮提示/卡片/主题/皮肤菜单）即时刷新，无需刷新页面。
- 语言下拉新增「跟随系统 / Follow system / Как в системе」选项（`value=auto`，清除本地覆盖）；切换语言后就地刷新静态文案，不再需要重建面板。
- 面板自己的语言选择只作用于本插件，**不回写宿主语言**，避免两个语言开关互相打架。

## 1.5.17 — 2026-12-19

功能：多语言操作面板（中文 / English / Русский）

- 面板全部 UI 文案（标题、区域卡片、主题方案、全局统一、框选工具条、字体安装、快速上手指南、设置分区、推荐插件列表、皮肤菜单）接入三语言，运行时按宿主语言自动选择（`navigator.language`：zh / en / ru），并在面板右上角新增语言切换下拉，可随时手动切换、立即重绘。
- 新增 `locale/en.json`、`locale/ru.json`，与 `locale/zh.json` 一起提供 `meta.title` + `meta.description` 三语言（供插件市场/设置页显示）。
- 区域名做「显示本地化、存储保留原名」：内置区域（左侧栏/对话区/输入区…）与分组名按当前语言显示，用户自定义区域名保持原样，主题方案与已存配置不受影响。
- 回应 issue #4（Please add english or russian translation）。

## 1.5.16 — 2026-11-26

性能：删除 5s 空转定时器

- `lib/client.js` 原 `setInterval(feApplyRecBadges, 5000)` 删除，改为在设置分区注册成功后 `setTimeout(feApplyRecBadges, 1500)` 注一次；`feMarkRecBadge` 对已插入的行本就提前 return，原定时器不是刷新而是每 5s 空跑一批 DOM 查询。

# Changelog


## 1.5.15 (2026-11-16)

### 图标配色：写死品牌色，深色主题下不再看不清

- 根因：原 `icon.svg` 用 `stroke="currentColor"`，而 DSH 以 `<img>` / CSS `background-image`（data-URI）方式渲染插件图标，SVG 作为独立文档时 `currentColor` 取初始值黑色 —— 深色主题深底上几乎不可见。
- 改法：`currentColor` → 写死品牌色 `#7C5CF5`；几何、`viewBox`、线宽一律不变；浅色（#F2F3F5）与深色（#212227）两种底色实测均清晰。
## 1.5.14

### 文档补全（功能一致性审计）
- 新增「## 版本提醒」：v1.5.9 `↑` 检查更新按钮、v1.5.10 行内浮标、v1.5.11 有新版本标红 `#ff4d4f`、v1.5.13 导航图标与技能浏览器统一为「悬浮球」。
- `README-zh.md` 更新日志补 v1.5.9 ~ v1.5.13（原来停在 v1.5.5）。
- 皮肤数量统一：**130 款 8 组**（README-zh 原写 128 款、README 正文的分组句只列 5 组）。
- 字体说明补「1 款随包内置（Comic Neue），其余 7 款运行时联网下载」。

## 1.5.13

- 设置页导航图标与技能浏览器统一为同一颗「悬浮球」（圆环 + 中心点 + 轨道弧）：字体插件这条分区是兜底分支，三件插件共用同一个「悬浮球导航」界面，图标必须一致。

## 1.5.12

- 设置页导航图标改成字体语义（A + a）：注册 `settings.section.icon` 槽（id 必须等于分区 id `dsh-font-enhancer`），宿主不再回退通用齿轮。

## 1.5.11
- v1.5.11：有新版本标记改为红色，与其它插件一致。

## 1.5.10
- v1.5.10：更新提示改为行内浮标，不再弹系统对话框。

## 1.5.9
- v1.5.9：面板头部图标行开头加「检查更新」按钮（↑，与其他插件同一套接口）。

## 1.5.8

- 作者插件列表排序与文案同步（套件置顶 + 按下载量降序）；本插件为未装 skill-browser 时的兜底分区

 
## 1.5.7 — 2026-11-12

### 修正
- 兜底分区「作者插件」列表 13 条介绍按真实功能重写，并在每条末尾加 npm 累计下载量（悬停显示截至 2026-11-12）。

## 1.5.6 — 2026-11-12

### 新增
- 独立「悬浮球导航」分区（未装 skill-browser 时的兜底分区）里，「作者插件」列表新增作者套件 `dsh-loyalchiiina-plugin-pack`（一键装齐 14 个插件）。

## 1.5.5 — 2026-10-30

### 🔴 修复：悬浮球光环（rim）不旋转了

用户反馈「光环不旋转了」，与 `dsh-todo-float-ball` / `dsh-skill-browser` 两个技能球对比后定位到两处同源问题。

**根因一：`transform:none !important` 把动画帧摁死。**

换肤层 `skinBallCss()` 里所有声明都经 `imp()` 统一追加 `!important`，
conic 兜底环那条规则末尾带了 `transform:none`，于是变成 `transform:none !important`。
按 CSS 规范，`!important` 的普通声明优先级**高于** `@keyframes` 关键帧里的同名属性，
所以 `rimSpin` 虽然一直在跑，每帧的 `transform:rotate(...)` 都被这条声明覆盖掉
→ 视觉上光环停在 0 度不动。

**根因二：皮肤自带的 rim 模板把静态 transform 也变成了 `!important`。**

`skinBallCss()` 把真实 RIM 选择器传给了 `SKIN.fx()`，导致部分皮肤自带的 rim 模板里的
静态 `transform`（星环 06 `rotate(-16deg) scaleY(.42)`、磁悬浮轨道 18
`rotateX(66deg) rotate(-18deg)`）同样经 `imp()` 变成 `!important` 落到环带上，
把光环压扁、斜挂。

**修法**

1. 删掉 conic 兜底环规则末尾的 `transform:none;`，与两个技能球完全同款
   （`animation:rimSpin 7s linear infinite;pointer-events:none`）。
2. `SKIN.fx()` 的 `RIM` 参数改传一个不存在的选择器，让皮肤自带的 rim 模板落空，
   只保留 band / extra 部分，环带旋转不再被皮肤静态样式干扰。

### 🎨 调整：面板头部 GitHub Star 图标改为黑白

星标原本是内联 SVG，`stroke="currentColor"` 配的是主题灰白，但被
`#dsh-fe-panel a{color:var(--fe-accent)}`（基础层）与同名的 `!important` 规则（换肤层）
刷成了强调色，默认强调色是蓝的 → 看着是蓝色星星。

新增两条高特异性规则，把它钉回主题前景色 `var(--fe-fg-1)`（深色皮肤下为白、
浅色皮肤下为黑），悬停也只微亮边框、不再变彩色。

### 兼容性

- 内核声明不变：`engines.dsh >=0.1.7-rc.1`，`engines.node ^22.19.0 || >=24.0.0`。
- 本次实测环境：DSH 内核 `0.2.1-rc.3`、桌面端 `2.0.20-next`、Node `24.19.0`。
## 1.5.3 — 2026-10-23

### 🔴 修复：一键安装的字体从来没生效过（用户实测「装完选了一点变化都没有」）

这是本插件最严重的一个 bug，从第一版就在，且**只靠读代码看不出来**——
因为每一步都"看起来成功了"：进度条走完、文件确实躺在字体目录里、
下拉列表里也确实多了一个名字。

**根因：只复制文件，从不注册。** 旧版 installFont 的全部工作就是
`copyFileSync` / `downloadTo` 把 .ttf 写进
`%LOCALAPPDATA%\Microsoft\Windows\Fonts`，然后 resolve `{ok:true}`。
全插件 grep `AddFontResource|reg add|RegSetValue|CurrentVersion\Fonts`
零命中 —— 既没写 `HKCU\Software\Microsoft\Windows NT\CurrentVersion\Fonts`，
也没调 `AddFontResourceW`。那个目录只是「用户字体存放处」，
**不写注册表就等于没有安装**：系统不认、Chromium 也不枚举。

实测铁证（修前）：目录里 `LXGWWenKai-Regular.ttf`（19073964 B）与
`ZCOOLKuaiLe-Regular.ttf`（1514968 B）早已存在，但
`System.Drawing.Text.InstalledFontCollection` 共 285 个字体族、
注册表 HKLM+HKCU Fonts 共 362 项里，`WenKai|Kuai|Baloo|Fredoka|Nunito|Caveat|文楷|得意`
**全部零命中**。

**修法（两条腿，缺一不可）**

1. **系统侧**：新增 `registerFontWin(filePath, family)` ——
   先 `reg.exe add HKCU\...\Fonts /v "<Family> (TrueType)" /d <绝对路径>`（免管理员），
   再经 PowerShell（`-ExecutionPolicy Bypass`，本机禁 .ps1）`Add-Type` 调
   `AddFontResourceW` 并 `SendMessageTimeoutW(HWND_BROADCAST, WM_FONTCHANGE)`，
   立即生效、无需重启。安装、重装（already 分支）、上传三条路径全部接上。
   > 重装分支也要注册，这点很关键：老版本已经把文件下好了，
   > 若只在「新下载」时注册，那些用户永远修不好。
2. **页面侧**：新增 `GET /installed-fonts`（返回本机已装字体 + 全部别名）与
   `GET /user-font?file=xxx.ttf`（直接吐 .ttf 字节）。客户端
   `feSyncInstalledFonts()` 拉清单后为每个别名生成 `@font-face`
   注入 `#dsh-fe-fontfaces`。这样即使系统枚举因会话缓存/权限不刷新，
   CSS 也一定命中真实文件。

顺带把「已装」状态做进 UI：面板里已安装的推荐字体直接显示
**✅ 已安装** 并禁用按钮，不再让用户对着已装字体反复点「一键安装」。

### 🔴 修复：5 个字体下载地址已 404

| 字体 | 旧地址 | 现状 |
|---|---|---|
| Baloo 2 | `.../ofl/baloo2/Baloo2-Regular.ttf` | 404 —— Google Fonts 已改为可变字体 `Baloo2[wght].ttf` |
| Fredoka | `.../ofl/fredoka/Fredoka-Regular.ttf` | 404 —— 实为 `Fredoka[wdth,wght].ttf` |
| Nunito | `.../ofl/nunito/Nunito-Regular.ttf` | 404 —— 实为 `Nunito[wght].ttf` |
| Caveat | `.../ofl/caveat/Caveat-Regular.ttf` | 404 —— 实为 `Caveat[wght].ttf` |
| Smiley Sans | `.../smiley-sans/releases/download/v2.0.1/SmileySans-Oblique.ttf` | 404 —— 该 release 只发 zip，无散装 ttf |

现在统一改走 jsDelivr 镜像（`cdn.jsdelivr.net/gh/google/fonts@main/...` 与
`cdn.jsdelivr.net/npm/@fontpkg/smiley-sans@2.0.4/...`），逐个 GET 校验过
TTF magic `00010000` 与字节数（Baloo2 683200 / Fredoka 159184 /
Nunito 276932 / Caveat 403648 / SmileySans 2629764）。
霞鹜文楷保持原 GitHub release 地址（实测 200、19073964 B）。

### ✨ 改进

- 字体目录新增 `family` 字段（真实家族名，从 TTF `name` 表核对），
  作为注册表值名与 CSS `font-family`；族名写错 = 装了个永远不会被命中的字体。
- 自备字体上传同样注册进系统，并把别名记入
  `~/.dsh/data/dsh-font-enhancer/user-fonts.json`，重启后仍可解析。
- 新增 `/installed-fonts`、`/user-font` 两条路由（共 11 条）。

### 📄 文档

更正「内置 8 款字体」的说法：**随包内置的只有 Comic Neue 一款**（57248 B），
其余 7 款首次安装时联网下载。README.md / README-zh.md / README-hi.md /
README-es.md / README-pt.md 与 `package.json`、`locale/*.json` 全部同步。
## 1.5.2 — 2026-10-19

### 🔴 修复：新增框选区域导致内置预设全丢 + 框选区域重启后失效

这两个是用户实机测试发现的真 bug，其中第一个是 1.5.2 修 issue #1 时**我自己引入的**。

**① 新增一个框选区域后，重启只剩它一个（内置预设全消失）**

修 issue #1 问题三时把加载逻辑写成「只要有框选区域，就只保留框选+自定义组」，
本意是防止内置组覆盖用户区域，但方向错了——`filter` 把 9 个内置预设直接丢掉，
用户看到的就是「加一个框选，其余全没了」。

现在：框选区域**追加**在预设之上，两者共存。唯一例外仍是同名——用户框选的
区域若与某个预设同名（例如自己框出一个「对话区」），以用户的为准替换掉预设；
同名框选之间只保留第一个。

用真实 `settings.json`（10 个区域：9 预设 + 1 框选）跑 `loadSettings`：
改前输出 9 个全是框选（预设归零），改后输出 10 个（9 预设 + 1 框选）。

**② 框选区域重启后选择器失效**

旧代码给框选元素打的标记是运行时属性 `data-fe-reg="uid"`，选择器就写成
`[data-fe-reg="uid"]`。这个属性只在当次会话的 DOM 上存在，**重启后界面重建、
属性消失，选择器匹配 0 元素**，整个区域失效。

现在框选时**同时**写入结构稳定路径，两条选择器逗号并联（CSS 里是 OR）：

- `[data-fe-reg="uid"]` —— 本次会话内精确命中
- `[data-slot="conversation.input.dock"] > div:nth-of-type(2) > span:nth-of-type(1)` —— 重启后照样有效

为此重写了稳定路径的推导规则：

- `stableSelFor` 优先级重排为 **data-slot > data-* > id > class > tag**。
  旧实现把 class 排在 data-* 之前，路径里塞满 CSS-Modules 哈希类名
  （形如 `.mMKm6W_dockInner`），这类名字随构建变化，重启/升级后基本必然失效。
- `stablePathFor` 一旦向上遇到 `data-slot` 锚点就停止收集并把它作为根，
  锚点**内部**各层改用 `tag:nth-of-type(n)`。既避开哈希类名，
  又不会像裸 tag 那样过度匹配（`div > span` 会命中整个区域的同类元素）。

**已失效的历史框选区域**：# 由于 `data-fe-reg` 属性早已随上次重启消失，
无法反推稳定路径，自愈逻辑只能标记 `_stale` 提示重框——这类区域需要**重新框选一次**，
之后就会带稳定路径、能跨重启存活。

### 变更：两个默认区域改名

| 旧名 | 新名 | 定位（`data-slot`） |
|---|---|---|
| 底部操作栏 | **底部左侧边栏** | `sidebar.footer.action` |
| 对话栏底部区域 | **todo进度** | `conversation.input.dock` |

选择器与颜色均未变动，只改显示名。老用户设置里存的旧名会被
`REGION_NAME_MIGRATIONS` 自动迁移到新名（`normRegion` 内统一改写，
localStorage 与宿主快照两条加载路径都覆盖），不会出现新旧两名并存。

### 修复：三条社区 issue（#1 / #2），全部经实机回归验证

**① 桌面端重启后配置全丢（issue #1 问题一，最高优先级）**

DSH 桌面端页面跑在自定义协议 `dsh-app://app`，每次完全重启后 origin 变化，
而 `localStorage` 按 origin 隔离 → `regions` / `themes` / `unified` 全部归零。
宿主半其实早已提供 `/dsh-font-enhancer/get` 与 `/set`（写
`~/.dsh/data/dsh-font-enhancer/settings.json`），但客户端从未调用过。

现在：`saveSettings` 双写（localStorage + 400ms 去抖 POST `/set`）；
`apply()` 启动时先异步 GET `/get`（上限 1.5s，超时照常启动不卡），
拿到快照后按 `__savedAt` 比较新旧并合并——主题与自定义字体取并集防丢，
区域以更晚保存的那份为准。跨重启、跨端口、跨 origin 都不再丢配置。

**② 「👁 范围」对多数区域不可见（issue #1 问题二）**

DSH 的 slot 锚点元素（`[data-slot=...]`）是 `display: contents`，没有盒模型，
`outline` 画在上面完全不可见，用户误以为描边功能坏了。
`showScope()` 现在检测 `getComputedStyle(el).display === "contents"`，
改为描其有盒模型的直接子元素（子元素也全是 contents 时再退一代）。

**③ 有「框选」区域时「自定义」组被静默丢弃（issue #1 问题三）**

`loadSettings()` 旧逻辑：只要存在任意「框选」区域，就
`filter(group === "框选")`，把用户手动新建的「自定义」组区域一并丢弃，
随后 `persist()` 将其永久覆盖（无法找回）。
现在保留「框选」+「自定义」两组，只淘汰内置预设组。

**④ 悬浮球刷新后消失、约 60 秒才出现（issue #2 第一点）**

旧代码只在 `apply()` 里调一次 `feApplyBallVisibility()`，而那时 `buildUI`
还在等 `DOMContentLoaded` / `document.body` 就绪，球尚未创建 → 该次调用落空，
只能靠 `feWatchBall()` 的 1s×120 轮询在最多 60 秒后才补上显隐。
另外 `buildUI()` 在 `document.body` 为空时直接 `return` 且无重试。
现在：`buildUI()` 加 250ms×40 的短间隔重试；`buildUI()` 挂载完成后立即
调用一次 `feApplyBallVisibility()`。轮询仅作热重载兜底保留。

**⑤ 对话区字号分级被宿主规则压掉（issue #2 第二点）**

宿主对对话区文字使用带 `!important` 的高特异度规则，本插件原有的
`sel, sel *, sel text` 特异度不足，同等 `!important` 下比不过 → 字号设置
在对话区不生效。现在额外生成一条 `:is(sel):is(sel):is(sel)` 三倍特异度规则
（匹配同一批元素、只带 font-size/line-height，仍全 `!important`），
稳定压过宿主规则。字体/颜色规则保持原权重不变（避免误伤）。

**⑥ 热重载后新代码完全不生效（本次实测发现，非 issue 报告）**

客户端 bundle 被重新求值（页面刷新 / HMR）时，上一次实例留在 DOM 里的
`#dsh-fe-root` 不会被自动移除，而 `buildUI()` 开头的「已存在就 return」
守卫会让新实例永远建不出 UI —— 表现为悬浮球停在旧状态、**新代码一行都不生效**，
且控制台无任何报错，极易被误判成「改动没写进去」。
现在 `apply()` 建 UI 前主动摘掉残留的旧 root 并清空模块级引用。

### 新增：默认区域扩为 10 项 —「底部对话信息栏」

用户实机框选了一个「底部对话信息栏」并确认跨重启可用后，要求把它固化为内置默认项
（原来只能靠手框，`data-fe-reg` 机制在重装/换包名后仍可能失效）。

**定位依据（真实 DOM 逐层 dump 取证，2026-10-18）**：

```
conversation.composer.bar
└─ div:nth-of-type(1)
   └─ div:nth-of-type(2)
      ├─ div[data-slot="conversation.composer.dock"]   ← 「28 轮 1650 步·227 tok/s」「293M tok·缓存命中 98%」
      └─ span                                          ← 右侧百分比「23%」
```

采用**两个并列选择器**（CSS 里逗号 = OR）：

```js
'[data-slot="conversation.composer.dock"],
 [data-slot="conversation.composer.bar"] > div:nth-of-type(1) > div:nth-of-type(2)'
```

- 第一个是稳定的 `data-slot` 锚点，不受 CSS-Modules re-hash 影响 —— 主锚点。
- 第二个是外层父节点，把右侧百分比一并纳入 —— 单用 `data-slot` 时它不在范围内
  （实测 `textContent` 对比：前者尾部是「98%」，后者多一个「23」）。
- 颜色取深粉 `#FF1493`，分组归「对话区」。

**`SCHEMA_VERSION` 22 → 23**：已装过插件的用户，`regions` 存在于 localStorage 与
宿主快照里，`loadSettings()` 根本不会读 `DEFAULT_REGIONS()`，不升版本号就永远
拿不到第 10 项。

### 🔴 修复：版本升级会清空用户的「框选」区域

改上面那次版本号时发现的连带隐患 —— 升级分支原来是：

```js
var fresh = { regions: DEFAULT_REGIONS(), themes, unified, customFonts, ver };
//              ^^^^^^^^^^^^^^^^ 用户框选区域在这里全部丢失
```

注释写的是「keep themes & unified & customFonts」，但 `regions` 直接整份替换，
意味着**schema 每升一次版本，用户就要重新框选一遍**，属数据丢失级 bug。

现在的口径：

1. 默认项以 `DEFAULT_REGIONS()` 为准；
2. 用户的「框选」/「自定义」区域**追加**回来；
3. **同名**（例如用户手框过「底部对话信息栏」，而它现在已是默认项）→ 用
   **默认项的选择器**（纯 `data-slot`，永不受 re-hash / `data-fe-reg` 重建影响）
   ＋ **用户的样式设置**（字体/字号/行高/颜色…）。既拿到稳定锚点，又不丢外观；
4. 其余框选原样保留，不重复 push。

隔离实跑（抽取 `DEFAULT_REGIONS` / `normRegion` 真跑，模拟「ver 22 + 10 区域 +
一个同名框选 + 一个自框区域」）：

| 断言 | 结果 |
|---|---|
| 区域数 = 10 默认 + 1 自框 = 11 | ✅ |
| 含 `data-fe-reg` 的脏选择器被替换成 `data-slot` | ✅ |
| 用户颜色 `hsl(254, 90%, 50%)` 保留 | ✅ |
| 用户自框的其它区域保留 | ✅ |
| 原 9 个默认项一个不少 | ✅ |

真机探针复核（`SCHEMA_VERSION=23`，10 项）：两个选择器均 `HIT`，
`font-family=Garamond, "Microsoft YaHei", sans-serif`、`color=rgb(66, 13, 242)`
（= 用户设的 `hsl(254,90%,50%)`）确实落到元素上，不是只存在于列表里不生效。

### 验证

- 真机浏览器探针（`console.error` 上报，实测后已全部清除）：
  - 悬浮球 `ball=true / display=flex / visibility=visible`
  - 宿主持久化回读 `9regs`（跨重启存活）
  - 范围描边逐区域落点 `1,526,2,1,1,1,6,2,1`（9 个区域全部真正描到，修复前 8 个为 0）
  - 字号叠权规则生成 36 处 `:is():is():is(`、18 条 `font-size !important`
  - `#dsh-fe-root` 数量 = 1（无热重载残留）
- 真实函数沙箱回归（抽取 `withText` / `boostScope` / `buildRegionCss` 实跑）：
  `body` 特殊处理保留；`:is()` 三倍叠权输出正确；字号/行高单独成规则。
- `mergeSnapshot` + `loadSettings` 三场景回归：宿主更新优先 / 本地更新优先 /
  **有框选时同时保留框选+自定义、淘汰预设**（issue #1 问题三的关键断言）。
- 回归中发现并修掉一个自引入 bug：`mergeSnapshot` 漏带 `ver` 字段会导致
  下游版本迁移分支误判，用 `DEFAULT_REGIONS()` 覆盖掉刚恢复的区域。
- 另修掉一个自引入事故：清理探针时整行匹配误删了 `feLoadHostSettings` 内的
  `finish()` 定义，导致 `ReferenceError: finish is not defined`、插件完全起不来。
  现已恢复，并在源码该处留下警示注释。


## 1.5.1 — 2026-10-14

### 合规性改进（无功能改动）

本次为**纯元数据与文档改动，未触碰任何运行代码**（`lib/*.js` 与上一版逐字节一致）：

- **包元数据**：`engines.node` 对齐 DSH 运行时（`^22.19.0 || >=24.0.0`）；补 `packageManager`；`files` 白名单补上裸目录 `lib`、`locale/*.json`、`icon.svg` 与多语言 README；`exports` 补 `./locale/*.json` 与 `./icon`。
- **交付元数据**（官方插件契约要求）：新增 `locale/en.json` 与 `locale/zh.json`（含 `meta.title` / `meta.description`），新增 `icon.svg`（插件管理器显示用图标，不再显示裸 id）。
- **多语言文档**：新增 `README-zh.md` 中文说明；`README-es/pt/hi.md` 标题与主 README 对齐。

以上改动使插件通过官方 `dsh-plugin-dev check` 全部检查项（`P=12 F=0 W=0`）。

### Compliance improvements (no functional changes)

This release is **metadata and documentation only — no runtime code was touched** (`lib/*.js` is byte-identical to the previous version):

- **Package metadata**: `engines.node` aligned with the DSH runtime (`^22.19.0 || >=24.0.0`); `packageManager` added; `files` allowlist now includes the bare `lib` directory, `locale/*.json`, `icon.svg` and the multi-language READMEs; `exports` gained `./locale/*.json` and `./icon`.
- **Display metadata** (required by the official plugin contract): added `locale/en.json` and `locale/zh.json` with `meta.title` / `meta.description`, plus `icon.svg` so the plugin manager shows a real name and icon instead of a bare id.
- **Multi-language docs**: added `README-zh.md`; `README-es/pt/hi.md` headings aligned with the main README.

With these changes the packages pass every official `dsh-plugin-dev check` item (`P=12 F=0 W=0`).

---

## 1.5.0 - 展开面板全面统一（标题改名 · 字号/方框归一 · 背景分层 · 隐藏重复皮肤栏）

针对用户反馈的四项界面问题做根治性重写，并把面板标题改为「字体DIY悬浮球」。

### 🔴 根因修复：CSS 选择器与 HTML 结构错配（"背景时有时无"的真凶）

HTML 里这些元素**只有 class、没有 id**，而 CSS 却全部写成了 ID 选择器：
`#dsh-fe-themeblock`、`#dsh-fe-card`、`#dsh-fe-card-body`、`#dsh-fe-card-head`、
`#dsh-fe-customfont`、`#dsh-fe-guide`、`#dsh-fe-body-col`、`#dsh-fe-italicrow`、`#dsh-fe-colorrow`。

结果：**基础样式从未命中**，只在换肤后被皮肤层"补"上一部分 —— 因此表现为
"有时候有背景、有时候没有"，且换肤前后差异极大。现已全部改为真实 class 选择器。

### 字号不再混乱

- 旧版用 `#dsh-fe-root *{font-size:13px!important}` 钉死全局面板字号，
  各处 HTML 又各自内联 `font-size:10.5/11/12/13px` 互相打架。
- 现在只有 **5 档**：`10.5 / 11.5 / 12.5 / 14 / 16`，全部走设计变量；
  **面板内联 `font-size` 已清零**（实测面板内字号集合恰好只剩这 5 个值）。

### 方框（按钮/输入框/色块）尺寸归一

- 卡片右侧动作按钮原是彩色 emoji（`➕👁🎲🎨⟳✕`），字形宽窄与配色随系统 emoji 字体变化
  → 改为**等宽等高的单色 SVG 图标**（24×24），中文说明移入悬停提示；
- 色块高度原先 24px、同行下拉框 28px → 统一为 `24 / 28 / 34` 三档；
- 面板内其它按钮（工具条、主题块、字体清单）字号与高度同档对齐。

### 背景分层，杜绝"文字后没背景"

新增三层背景 token：面板 `--fe-bg-1` / 区块 `--fe-bg-2` / 控件 `--fe-bg-3`，
**每一层都有显式底色**，不再依赖某一层恰好被皮肤补上。

### 换肤与尺寸解耦（换皮肤后布局不变）

- 皮肤层原先写了 60 余条 `padding/height/border-radius` 且全部带 `!important` 后置，
  与基础层互相覆盖 → 方框大小跟着皮肤乱变。
- 现在皮肤层**只改颜色 token，零尺寸属性**；新增按皮肤底色亮度自动判定
  `data-fe-tone="light|dark"`，浅色皮肤下控件底色自动翻转为半透明白。
- 强调按钮（随机颜色）前景色按皮肤渐变亮度自动选深字/白字，浅色皮肤下不再糊成一片。

### 隐藏重复的「悬浮球皮肤 · 三球同步」栏

该栏的下拉与右上角 🎨 皮肤菜单**功能完全重复**（皮肤同步能力已在别处实现），
现整块隐藏（`display:none`）；`select` 元素仍保留在 DOM 中，皮肤系统同步逻辑不受影响。

### 顺带修复

- **框选工具条样式失效**：它挂在 `<html>` 下、并非面板后代，取不到面板上的 token，
  原先只写 `#dsh-fe-panel` 导致其背景/高度失效（浅色皮肤下会留一根深色浮条）。
  现将 token 同时声明到 `#dsh-fe-pickbar`，并在其挂载后补套皮肤基调。
- **卡片两列高度失衡**：实测左列内容底 102px、右列 174px（左列空出 72px），
  将「斜体」移至左列后留白降至 24px。
- **同一卡片内标签风格不一**：`字号/行距` 嵌在 `.dsh-fe-row>div` 中，
  不是 `.dsh-fe-body-col` 的直接子元素，微标签规则漏掉它们（10.5 vs 12.5 两种大小）；
  「斜体/文字颜色」则被微标签规则误命中（大写+粗体）。两处均已修正。
- **面板标题**：「字体区域设置」→「**字体DIY悬浮球**」，悬浮球悬停提示同步更新。

### 验证

- `node --check` 语法通过；DOM-stub 探针 **24/24** 全绿；
- 真实 Chromium 渲染：原版皮肤 + 皮肤 01/04/28（深/浅）；
- **换肤不变性**：原版 ↔ 01 ↔ 04 ↔ 28 互切后，图标按钮仍 24×24、工具条宽度仍一致，
  **只有颜色变化**，布局与字号集合完全不变。

## 1.4.13 - 官方 DSH 兼容声明与引擎版本口径修正

依照 DeepSeek Harness **官方规范**（`packages/boot/app-boot/README.md`）修正兼容性声明。

- **新增官方 DSH 兼容声明**：内核检查的是 `peerDependencies` 中的
  `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 范围，**不读取 `engines.dsh`**。
  现已在 `peerDependencies` 与 `devDependencies` 同范围声明：
  `@deepseek-ai/cordis` `^4.0.2`、`@deepseek-ai/dsh` `>=0.1.7-rc.1`。
- **引擎口径修正为内核版本**：此前 `engines` 只写 `node`，未声明 DSH 内核要求；
  现补 `engines.dsh = >=0.1.7-rc.1`（内核版本口径，非客户端/外壳版本）。
- 说明：`^0.1.7` **不匹配**预发布内核 `0.1.7-rc.2`，故范围使用显式预发布下限。

无功能变更。



## v1.4.11 (2026-09-17) — 文档与描述双语化

- **package.json description 改为中英双语卖点式**：先说价值（DSH 界面字体全权 DIY），再列能力（按区域自定义 / 框选建区 / 全局统一 / 主题保存切换 / 随机生成 / 一键下载可爱字体 / 双端可用），npm 与插件市场列表页一眼看懂插件做什么。
- **README 顶部新增宣传区**：中英双钩子（「DSH 的界面长什么样，你说了算。」/ "You decide what DSH looks like."）+ 字体区域设置面板截图 + 图注 + 「为什么值得装」中英段落。原有全部技术文档（区域样式 / 全局统一 / 皮肤 / 主题 / 随机 / 面板 UI / 安装）原样保留。
## v1.4.10 (2026-09-14) — 三球皮肤统一修复
- **面板底色统一**：字体球 `#dsh-fe-panel` 此前从未被皮肤层覆盖自身背景（基础硬编码深灰），切浅色主题（04 全息幻彩 / 08 极地冰川 / 28 月白纸墨）时与 todo/技能球面板不一致；现改用与两球完全相同的 `linear-gradient(var(--pbgA),var(--pbgB))`，128 主题全对齐。
- **hintC 次要文本对比度修正**：08/09/11/17 四主题的 hintC 与面板底 WCAG 对比度不足 3:1，已加深/提亮到 ≥3.4。
- 配套：技能球补齐 50+ 漏网类的皮肤覆盖（详情正文/tab/开关/批量菜单等），三球共享的 128 皮肤在浅色主题下文字全部达标（正文 CR≥11）。



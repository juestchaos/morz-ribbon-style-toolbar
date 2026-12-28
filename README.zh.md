# morz-ribbon-style-toolbar

Morz 编辑器的 Ribbon 风格格式工具栏插件。

把单行格式栏重排为两行分组 Ribbon：原生 **25 项**全部保留，另把藏在菜单里的 **正文**、**下划线** 提升为一级按钮，共 **27 个按钮**。

**启用即接管**：挂载后自动隐藏原生格式栏，编辑器顶部只留一条 Ribbon；关掉插件原生栏自动恢复。

> English documentation: [README.md](README.md). Morz 0.3.17 起，插件介绍弹窗会按界面语言选择对应语言的说明文件。

## 组内排布

行优先，每组每行 2 个（列数 = ⌈项数 / 2⌉），所以同组内语义相邻的两项始终并排，不会出现上下错开：

| 组 | 第一行 | 第二行 |
|---|---|---|
| 编辑 | 撤销、重做 | 清除格式 |
| 标题 | H2、H3 | 标题▾、正文 |
| 字符 | 加粗、斜体、下划线 | 高亮、注释、格式▾ |
| 段落 | 无序、有序、任务 | 引用、Callout |
| 插入 | 表格、图片、目录 | YAML、表情、代码块 |
| 视图 | 专注模式、全屏 | 阅读模式 |

## 安装

**插件市场**：Morz → 设置 → 第三方插件 → 市场 → 搜索「Ribbon 工具栏」（英文界面搜 "Ribbon Toolbar"）。

**手动**：把 `manifest.json`、`main.js`、`icon.svg` 放进 `%APPDATA%\com.morz.editor\plugins\morz-ribbon-toolbar\`，再到设置 → 第三方插件 → **刷新** → 启用。
目录不对时：设置 → 第三方插件 → 「打开目录」，把本文件夹复制进去后刷新。

## 行为

| 项 | 说明 |
|---|---|
| 挂载位置 | `ctx.ui.floatingHost`（回退 `.editor-pane`），`position:sticky` 贴在编辑区顶部；切换文档时若宿主换了面板会跟随 |
| 重复挂载 | 幂等：挂载前清掉历史 `.mzr-ribbon` 与旧样式，热重载不会叠出两条 |
| 收起 / 展开 | Office 式：右侧常驻箭头把两行 Ribbon 收成一条 **28px 的组名条**（6 个组名 pill），点任一组名弹出该组全部功能；再点箭头展开。双击组名同样切换；状态写入设置，重启保持。命令面板：「Ribbon：收起 / 展开工具栏」 |
| 完全隐藏 | 右上角第二个按钮（斜杠眼睛）：Ribbon 从页面上彻底消失，同时把原生格式栏还回来。恢复三条路：**双击编辑区顶部边缘**、命令面板「Ribbon：显示 / 隐藏工具栏」、设置面板「完全隐藏 Ribbon」开关。状态持久化，重启仍是隐藏 |
| 生效范围 | 仅 Markdown 文档视图。三重判据：`ctx.views.active().kind === "editor"`、编辑器 DOM 仍在页面上且有尺寸、路径以 `.md` / `.markdown` / `.mdx` 结尾；空白页、附件、插件视图（如日历）不显示 Ribbon，原生栏同时恢复 |
| 视图切换 | `ctx.views.onChange` 与 `ctx.active.onPathChange` 立即重算；另有 400ms 低频心跳比对判定结果兜底，只在结果变化时动 DOM |
| 卸载 | `deactivate` 与 `ctx.onDispose` 都走同一条幂等清理：移除 Ribbon 节点、弹出的面板与注入样式，并还原原生格式栏。安全模式 / 崩溃恢复后不会留下浮在所有视图上的幽灵工具栏 |
| 隐藏原生栏 | 默认开启，整槽隐藏 `.toolbar-top-slot`（41px 一并回收，不留空白）；设置里可关掉改成双栏并存 |
| 弹层 | 标题▾（7 项）、格式▾（9 项）、表情（46 个）、整组折叠（按组动态）均为插件自绘，`position:fixed` 自动避让边界 |
| 多语言（i18n） | 跟随宿主界面语言。manifest 的 `name` / `description` 写英文规范名，`nameI18n.zh` / `descriptionI18n.zh` 提供中文；运行期所有文案经 `ctx.i18n.t(key, { en, zh })` 实时获取，旧宿主没有 `ctx.i18n` 时回退中文 |

## 命令映射（27 项）

| 类别 | 数量 | 实现 |
|---|---|---|
| 直通 `ctx.editor.runCommand` | 21 | 清除格式、H2/H3、标题菜单、正文、加粗、斜体、下划线、高亮、注释、格式菜单 9 项、列表×3、引用、Callout、表格、目录、YAML、代码块、全屏 |
| 自建 / 近似 | 4 | 撤销、重做（SDK 未暴露 history，转发快捷键）、本地图片（`input[type=file]` + `vault.writeBlob`）、表情（内置面板） |
| 缺口 | 2 | 专注模式、阅读模式——宿主内建，插件无公开接口，点击给出明确提示 |

## 已知限制

- 行内格式的「激活态」为近似判断（依据光标邻近文本标记），不是语法树精确解析
- 「正文」（降为段落）依赖 `setHeading(0)`，SDK 未文档化，失败时会提示
- 隐藏原生栏依赖 `.toolbar-top-slot` / `.toolbar-top` 类名，属于文档未承诺的内部结构，宿主改版后可能失效
- 撤销/重做依赖向编辑器派发 `Ctrl/Cmd+Z`，非官方命令通道
- 分屏时只挂一条 Ribbon，非活动面板不再有自己的工具栏

## 权限

| 权限 | 用途 |
|---|---|
| `workspace` | 挂载 Ribbon 到编辑区，隐藏原生格式栏 |
| `views` | 读取 `ctx.views.active()` 判断当前是不是文档视图 |
| `editor:insert` | `runCommand` 派发全部格式命令 |
| `editor:direct` | 读取选区与光标状态，显示按钮激活态 |
| `settings` | 保存「隐藏原生格式栏」等开关 |
| `vault:write` | 本地图片写入 `assets/` |

## 更新记录

- **0.2.0** 采用官方建议的 `morz.` id 前缀：manifest 的 `id` 由 `morz-ribbon` 改为 `morz.ribbon-toolbar`，本说明里的手动安装目录同步为 `plugins\morz-ribbon-toolbar\`。无功能改动。注意：设置按插件 id 隔离存放，偏好会重置一次；旧 `morz-ribbon` 安装会在市场里显示为另一个条目
- **0.1.7** 补齐 i18n 支持，并按语言拆分说明文件。`manifest.json` 的 `name` / `description` 改为英文规范名并补 `nameI18n.zh` / `descriptionI18n.zh`，新增 `category: editing`；`main.js` 全部用户可见文案（按钮标签、菜单、弹层、通知、设置表单、命令名、ARIA 标签）改走 `ctx.i18n.t(key, { en, zh })` 并实时获取，跟随宿主界面语言，旧宿主没有 `ctx.i18n` 时回退中文。英文组名更长，折叠组 chip 增加英文宽度档（`mzr-en`）并与宽度计算同步。顺带修复折叠弹层里文字图标（`Body` / `正文`）被压在 16px 内与右侧标签粘连的问题。`README.md` 改为英文，中文说明移至 `README.zh.md`
- **0.1.6** 修复「插件不兼容，被强制停用」：`minAppVersion` 由 `0.3.0` 降到 `0.1.0`。Morz 存在两套版本号——对外 `0.1.x`（当前 0.1.15）与核心 `0.3.x`（exe 内 0.3.15），门槛写成 `0.3.0` 后按对外版本比较即判定「需要更新 Morz」，插件被停用。顺带核对 SDK 能力集 v1.2：`ctx.editor.view/cm/runCommand`、`ctx.views.active/onChange`、`ctx.ui.floatingHost`、`ctx.settings.*`、`ctx.timers`、`ctx.onDispose` 均在契约内，代码无需改动
- **0.1.5** 新增「完全隐藏」按钮（斜杠眼睛）：一键让 Ribbon 从任何视图消失并归还原生格式栏，双击编辑区顶部 / 命令面板 / 设置开关三处可恢复。**同时修掉一个 CSS 结构错误**：`.mzr-ribbon` 规则里被插进了一条 `.mzr-ribbon.is-off{display:none}`，导致整条规则连同 `padding` / `width` 一起作废、`is-off` 的隐藏从未生效——这也是此前「非 md 视图照样显示 Ribbon」的直接原因
- **0.1.4** 收起态重做为 Office 式组名条（28px）：右侧常驻展开/收起箭头，点组名弹出该组功能、双击组名切换；状态持久化。非 Markdown 视图误显时，一条 28px 的条不再挤占编辑区
- **0.1.3** 修复「插件视图（日历等）顶上仍挂着 Ribbon」：补 `views` 权限（缺它时 `ctx.views` 取不到，判定退化成只看路径，而路径在插件视图下仍是上一个 .md），并加「编辑器 DOM 是否还在页面上且有尺寸」这一硬判据与 400ms 心跳兜底；卸载路径补上节点与样式的清理，安全模式后不再留幽灵工具栏
- **0.1.2** 只在 Markdown 文档视图生效（已撤销发布）：按 `ctx.views.active().kind` 与文档扩展名判断
- **0.1.1** 首次公开发布。宽度按父容器测量，修复右侧面板打开时工具栏被覆盖；窄屏整组折叠为「组名 ▾」，保持两行结构与高度；重复挂载幂等，不叠画
- **0.1.0** 25 项功能映射、6 分组、两处弹出菜单

## 发布信息

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/juestchaos/morz-ribbon-style-toolbar |
| 插件 id | `morz.ribbon-toolbar` |
| 版本 / tag | `0.2.0` |
| Release | https://github.com/juestchaos/morz-ribbon-style-toolbar/releases |
| 最低客户端 | `0.1.0`（不设门槛；客户端 0.1.x 对外版本与 0.3.x 核心版本并存，门槛写死会误判） |
| 入口 | `main.js`，导出 `activate` / `deactivate` |
| 许可 | MIT |

## 作者

PKMer

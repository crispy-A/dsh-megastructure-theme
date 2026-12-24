# 设计档案 · 巨构艺术 / MEGASTRUCTURE — LUNAR GATE

> DeepSeek Harness 主题 · 设计说明与实现记录  
> 适用 DSH `0.3.0-rc.5`

把 DSH 从一间明亮的工具房，改造成一座**深空观测站**：巨大的苔覆月环从钴蓝群山与苔绿山谷之间升起，山脊托起一枚小小的月白碑标。界面退到低照度，让尺度、光与静默成为主角。

![插件详情页中的巨构艺术主题](images/detail.jpg)

## 概念

参考画面最有力的不是某一种颜色，而是**尺度反差**：几乎占满画面的环形构件、层层退远的钴蓝山体，以及山脊上小到只剩一个白色竖点的碑标。巨大的结构与微小的观察者同时存在，这正是“巨构艺术”的叙事核心。

主题把这种观看关系翻译成三层：

1. **月环即入口**：会话页由一幅 16:9 宽幅绘景铺满。苔覆月环从右侧山谷中升起，钴蓝环身上覆着苔藓与地衣，内缘是一弯月白；下方是宽阔的苔绿草甸、深林与雾谷。界面内容叠在它前面，由墨色遮罩保证可读。
2. **深空即画布**：底色是接近夜空的墨蓝 `#070c17`，而不是纯黑；侧栏、卡片、输入框与浮层各自只向上浮一个很浅的墨蓝色阶，像观测站的舱壁。
3. **碑标即信号**：设置行里的小环徽章、启用状态里的苔绿点，以及输入框下方的 `月环观测站 / LUNAR GATE 01` 签名，是画面中那枚小碑标在界面里的对应物。

主题名 **巨构艺术**（英文 **Megastructure art**），内部代号 **月环 / Lunar Gate**。界面用“月环观测站”作为叙事名，不假扮任何真实机构或产品。

## 色板

配色从用户提供的参考画面逐区取样：天穹与深谷的墨蓝、月环与山体的钴蓝、月牙边的月白，以及山脊的苔绿。取样避开参考图底部播放控件与手机状态栏，不沿用其中的人造界面色。参考图只用于取色与概念研究，不随仓库分发。

**墨蓝阶（表面与底板）**

| 角色 | 颜色 | 用途 |
|---|---|---|
| `--dsw-alias-bg-base` | `#070c17` | 应用画布、会话主底 |
| `--dsw-specific-sidebar-fill` | `#091222` | 侧栏与 Windows 标题区 |
| `--dsw-alias-bg-layer-1` | `#0c1629` | 第一层抬升面 |
| `--dsw-alias-bg-layer-2` | `#101d35` | 卡片、设置面板 |
| `--dsw-alias-bg-layer-3` | `#152747` | 更高一层浮起 |
| `--dsw-alias-bg-layer-4` | `#1c3258` | 最亮表面 / 选中底 |
| `--dsw-alias-bg-module-platform` | `#152846` | 设置卡、外观选项、步进器底座 |
| `--dsw-specific-input-major` | `#0e1a30` | 输入区域 |
| `--dsw-specific-bubble` | `#13243f` | 用户消息气泡 |

**钴蓝、月白与苔绿（光与字）**

| 角色 | 颜色 | 说明 |
|---|---|---|
| 主文字 `--dsw-alias-label-primary` | `#e9effb` | 月白，略带冷紫 |
| 次文字 `--dsw-alias-label-secondary` | `#aebdd9` | 雾面月白 |
| 三级文字 `--dsw-alias-label-tertiary` | `#8394b5` | 蓝灰 |
| 弱说明 `--dsw-alias-label-caption` | `#7589ab` | 最低可读文字层 |
| 品牌填充 `--dsw-alias-brand-primary` | `#d7e2ff` | 亮月白 |
| 链接 `--dsw-alias-link` | `#9db8ff` | 钴蓝光 |
| 业务强调 `--dsw-alias-state-business-primary` | `#86a4ff` | 标签、切换、焦点环 |
| 信息按钮 `--dsw-alias-button-info-fill` | `#7d9bff` | 发送按钮等高信息量控件 |
| 主描边 `--dsw-alias-border-l2` | `rgba(162,188,255,.14)` | 冷蓝发丝线；l1/l3/l4 依次为 8% / 20% / 28% |
| Success | `#8fbd78` | 取自苔绿山脊的受光面 |
| Warning | `#e0ae68` | 压低饱和的暖琥珀 |
| Error | `#f08d86` | 低饱和珊瑚粉 |
| Done / trajectory | `#abb5ff` | 月白偏紫的完成色 |
| Idle | `#4d5e7c` | 蓝灰消隐态 |

核心文字对比度（按 WCAG 2 相对亮度计算）：

| 前景 / 背景 | 对比度 |
|---|---:|
| 主文字 `#e9effb` / 画布 `#070c17` | 16.95:1 |
| 次文字 `#aebdd9` / 画布 | 10.32:1 |
| 三级文字 `#8394b5` / 画布 | 6.40:1 |
| 最弱说明 `#7589ab` / 画布 | 5.51:1 |
| 最弱说明 `#7589ab` / 卡片层 `#101d35` | 4.74:1 |
| 绿色成功态 `#8fbd78` / 画布 | 9.05:1 |

## 会话绘景：苔覆月环 · 绿谷

背景使用 **即梦 CLI** 生成，是主题中最大的位图资产；它与指令台星图一起嵌在 `client.js` 的 data URI 中，不请求外部资源。

![苔覆月环 · 绿谷](design/background-megastructure-green.webp)

### 即梦生成

- 画布：[巨构艺术 · 绿谷月环](https://jimeng.jianying.com/ai-tool/ai-canvas/f38e555a-0dce-4b74-b832-727208b128ad)
- 模型：**Seedream 5.0 Lite**；16:9 / 2K / 单张输出。
- **v2 文生图**：先建立“巨环从山谷升起、苔藓覆盖环身、下方苔绿草甸、左侧留深蓝暗部给界面叠字”的构图。构图命中，但颜色偏青绿。
- **v3 图生图**：保持 v2 构图，把湖蓝与青色推向墨蓝、深钴蓝与钴蓝，把草甸与苔藓改成更偏黄绿的苔绿并扩大绿色面积；v3 被选为最终底稿。
- 原始输出为 2560 × 1440，含平台标记；设计处理中裁去左缘 280 px 与下缘 160 px，得到 2280 × 1280 的干净底稿，再调色为墨蓝 / 钴蓝 / 苔绿。
- 调色后全图平均 RGB 约为 `(32, 50, 62)`；按色相统计，黄绿 + 青绿约占 **20%**，钴蓝约占 **61%**。最终 WebP 约 240 KB，质量 86。
- 完整公开身份（画布、节点、提交、资源）见 [jimeng-job.json](design/jimeng-job.json)；全尺寸成图见 [background-megastructure-green.png](design/background-megastructure-green.png)。

### 界面接入

- 仅在主题层生效且处于会话页时，通过以下选择器显示：

  ```css
  body[data-dsh-megastructure]
    #root [data-phase]:not([contenteditable]):not([role='status']):has([data-phase])
  ```

  `data-phase` 也被输入框 contenteditable 与创建卡状态 span 使用；这里只命中“自身带 phase 且包住另一个 phase 节点”的会话根，让 composer 与状态文字保持干净。
- `background-size: cover` + 46% 水平定位：月环中心落在画布右侧，月牙靠近右缘，草甸与绿谷从下缘展开，左侧与中上部留给正文。
- 叠层从下到上：**背景图** → **左下苔绿光晕** → **月环淡色内缘局部 ink scrim**（69% / 42%，0.74） → **正文区中央 ink scrim**（0.48） → **顶部/底部墨蓝渐变**。局部遮罩专门处理行尾文字跨过月环淡色内缘时的对比度。
- 侧栏在 `#091222` 上叠一条钴蓝 → 苔绿的极淡氛围光；Plugins、插件详情等非会话页复用同一张背景，叠 80% → 94% 的墨蓝遮罩（水平定位 58%），让全站属于同一座观测站。

## 主题层

主题通过 DSH 的 `ctx.theme.overrideTokens` 工作，是一层叠在 **Dark** 外观之上的完整 token 覆盖：

- 覆盖内置深色主题的全部 **149 个 `--dsw-alias-*`** token，并重映射 `--dsw-static-*` 与圆角 token，共 **242 个 token**。
- 圆角略收紧：`--dsw-radius-xs/sm/md/lg/xl/panel` 为 `4/7/10/14/18/24`，让面板更像精密设备而不是柔软气泡。
- 不更换系统界面字；题签、设置行 kicker 与底部签名使用本机可用的 `Cascadia Mono / SF Mono / JetBrains Mono / Consolas` 回退栈，不下载网络字体。
- 保留 DSH 原生的焦点环、滚动条、悬浮卡、toast、代码块、JSON 树、diff 与状态色语义，只改为同一套墨蓝 / 钴蓝 / 月白 / 苔绿语言。

### 设置行

在 **设置 → 通用** 的“外观”上方新增「巨构艺术」行（`settings.general.item`，order 9）：

- 左侧：60 px 小环徽章（月环 + 三层山脊 + 苔绿坡面 + 月白碑标）。
- 中部：题签、标题、静态 `使用中` / `In use` 徽章、说明文字、五色色板点。
- 右侧：`role="switch"` 的胶囊开关（`已启用` / `Enabled`）。启用态徽章与开关轨道使用苔绿；徽章保持静止，避免与开关重复强调。
- 窄于 520 px 时换行，开关移到文案下方并留出 74 px 缩进以对齐文案。
- 全部 UI 颜色使用 `--dsw-alias-*` token，因此在内置 Light、内置 Dark 与主题下都能自适应。Light 回退时，说明、题签与色板题注改用 `label-secondary`，保证浅底可读。

![设置 → 通用 中的巨构艺术行](images/settings.jpg)

### 对话输入框 · 观测指令台

用户要求继续做一套符合当前主题的对话输入框样式，并允许继续调用即梦 CLI。输入框的宿主行为（输入、附件、权限、模型、发送 / 停止、键盘与读屏语义）全部保留；观测指令台只是 CSS 造型加一个负责装饰读头的 slot 组件。

![观测指令台：待命状态](images/composer.jpg)

**造型**

- **卡体**：沿用宿主的 `[data-composer-card]`，加 1 px 透明边框与 `border-box` 渐变描边（左上月白/钴蓝 → 右下苔绿），内部用 `padding-box` 叠的墨蓝渐变压在星图嵌画上。卡片外仍有柔和落影；聚焦时加一层钴蓝光晕，顶部发丝线由 72% 提到 100%。
- **读头**：`conversation.input.overlay` 中渲染一条高 30 px 的装饰 rail：左侧小月环 + `DECK 01 — 观测指令台`（英文 `DECK 01 — OBSERVATION CONSOLE`），右侧五根刻度 + 苔绿点 + `星图 01`（英文 `CHART 01`）。文案只做舱位与星图编号，不伪装成链路状态；`LUNAR GATE` 只留在下方 dock 签名，避免重复。读头与四角定位括号全都 `aria-hidden="true"`、`pointer-events:none`。
- **主操作**：发送 / 停止按钮改成月白发光珠 —— 浅月白径向渐变、深墨图标（对比度约 **14.7:1**），外圈月白描边与钴蓝光晕；idle 时继承宿主 `:disabled` 的压低透明度，输入文字后点亮，生成中显示深墨停止方块。`+` 附件按钮改成带环形描边的暗钴蓝珠。模型、权限等控件保持宿主样式，只随同一张卡片。
- **文字**：输入区左右内边距对齐读头（20 px），占位文字改为 `label-tertiary`；**不固定字号**，继续跟随用户的 DSH 字体大小偏好（已在 12 px 下检查）。工具栏上方用一条低对比度渐隐细线与输入区分开。
- **范围守卫**：所有改变都挂在 `body[data-dsh-megastructure] [data-composer-card]:has(.mg-console-rail)` 上。主题关闭或没有 rail 的卡片（例如无工作区触发态）保持宿主原样；`prefers-reduced-motion: reduce` 下关闭全部新增过渡。
- **宿主选择器**：优先使用 `[data-composer-card]`、`[data-composer-input]`、`[data-composer-placeholder]`、`[data-input-scroll]` 等数据属性；主操作按钮用 `button[aria-busy]:not([aria-haspopup])` 精确命中，避免把同样带 `aria-busy="false"` 的模型触发器一起点上月白（这是开发中实际踩到并修掉的 bug）。

**即梦嵌画：指令台星图**

- 在同一画布新增 t2i 节点 `node_aa2g2v5pge`（Seedream 5.5，21:9 / 2K）：深墨蓝玻璃底的深空仪器面板，右侧是极细的星盘弧线、同心刻度与星点，右下是一段被月白照亮的苔绿山脊和一枚小月牙；无文字、无 UI 控件、无中心主体。任务 `succeeded`，原始 3024 × 1296。
- 裁去上缘 140 px，移除左上角的 `AI生成` 标记（右下未见其它平台标记），得到 3024 × 1156 的干净版；**不再做像素调色**，压成 1600 × 612、约 67 KB 的 WebP 后以 data URI 内嵌为 `COMPOSER_DATA_URI`。界面里出现的较暗对比度来自 CSS 墨色叠层，而非修改原画颜色。
- 生成身份、裁切与资源哈希在 [jimeng-job.json](design/jimeng-job.json) 的 `composerInset` 中；成稿见 [composer-inset-clean.png](design/composer-inset-clean.png) 与 [composer-inset.webp](design/composer-inset.webp)。

### 日常细节

- 底部签名为 `月环观测站 / LUNAR GATE 01`（英文 `LUNAR GATE OBSERVATORY / 01`），两侧细线由带绿芯的小环收束；核心有 4.8 秒缓慢呼吸，`prefers-reduced-motion: reduce` 下关闭。
- 主题激活时 `::selection` 使用 34% 钴蓝光覆盖。
- 所有装饰文字 `aria-hidden`，不进入读屏噪声。

## 交互与边界

- 主题以深色外观为基础，启用时「外观」中保持选中 **Dark**。
- **设置 → 通用 → 巨构艺术** 开关：关掉会恢复启用前的内置外观，并记住选择。
- 在「外观」中选择 **Light** 或 **System** 会退出主题；选择 **Dark** 则保持主题。之后可在「巨构艺术」行重新启用。
- 停用或卸载 bundle 会移除主题、背景、观测指令台与氛围图形；关闭主题后输入框立即回到宿主默认样式（已截图验证）。
- 当前为纯深色主题；未制作浅色版本。会话页的绘景只在会话根显示，设置页与 Plugins 使用压暗版本。
- 已在 Windows 上的 DSH `0.3.0-rc.5` 验证：中英文、刷新、外观回退、停用/重启用、设置行键盘语义，以及输入框的待命 / 输入中 / 生成中状态。

## 仓库结构

```text
.
├─ client.js                 Client 插件：242 个 token、内嵌绘景、设置行、观测指令台、dock 签名、状态守卫
├─ index.js                  Host 侧空实现（主题全部在 Client 层）
├─ cordis.patch.yml          bundle 插入声明
├─ package.json              @local/dsh-megastructure-theme@1.1.0
├─ icon.svg                  36×36 插件图标
├─ locale/en.json · zh.json  插件标题、描述与详情入口
├─ docs/
│  ├─ DETAIL.md · DETAIL.zh.md   插件详情页（单图文档）
│  ├─ preview.svg                 640×300 功能预览：真实背景 + 矢量 composer 采样
│  ├─ DESIGN.md                   本文件
│  ├─ images/                     设置、Plugins、插件详情与输入框截图
│  └─ design/                     最终背景、指令台星图与即梦生成记录
└─ README.md
```

## 说明与来源

- 界面与矢量图形（月环徽章、图标、旧版矢量背景、预览叠加层）为本项目原创；预览与插件图标不依赖网络字体。
- **AI 生成披露**：会话背景由即梦 CLI 的 Seedream 5.0 Lite 生成（16:9 / 2K）；指令台嵌画由即梦 CLI 的 Seedream 5.5 生成（21:9 / 2K）。平台标记均已裁去，最终界面只使用处理后的成稿；原始未处理稿留在作者工作区，生成身份与裁切记录在 [jimeng-job.json](design/jimeng-job.json)。
- 配色参考了用户提供的参考画面；该参考图不随仓库分发。
- 本仓库未附 LICENSE 文件；如需复用，请先与仓库作者联系。

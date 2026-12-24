# 巨构艺术主题 · Megastructure art theme for DeepSeek Harness

![巨构艺术主题：插件详情页中的苔覆月环、钴蓝群山与苔绿山谷](docs/images/detail.jpg)

> **苔覆月环从钴蓝群山与苔绿山谷之间升起，把 DSH 变成一座深空观测站。**

[设计档案](docs/DESIGN.md) · [插件详情](docs/DETAIL.zh.md) · [English detail](docs/DETAIL.md)

一个为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 制作的深色主题插件：**墨蓝画布、钴蓝辉光、月白文字与苔绿信号**。与常见“换底色”式主题不同，这个主题把会话页变成一幅全幅绘景，连侧栏、Plugins 与插件详情页也属于同一座观测站。

## 特点

- **全幅即梦绘景**：会话页使用一张 16:9 的“苔覆月环 · 绿谷”图像，由即梦 CLI（Seedream 5.0 Lite，2K）生成，再裁切、调色并内嵌进 `client.js`；运行时零网络请求。
- **完整的 242-token 主题层**：覆盖内置深色主题全部 149 个 `--dsw-alias-*` token，并重映射 `--dsw-static-*` 与圆角 token；不是只换其中几个背景色。
- **同一套色板，贯穿全站**：墨蓝 `#070c17`、钴蓝 `#4f73df`、月白 `#e9effb`、苔绿 `#8fbd78` 与五种色阶。新背景明显增加苔绿山谷与森林；界面用苔绿徽章、开关和信标呼应。
- **可读性优先**：月环淡色内缘、正文区、顶底与绿谷都叠了不同强度的墨色遮罩；全幅绘景不会牺牲聊天文字的可读性。
- **观测指令台式的输入框**：对话输入框换成一块“指令台”：卡内有 `DECK 01 — 观测指令台` 读头与微型刻度、钴蓝→苔绿的玻璃包边、四角定位括号，以及一张即梦生成的星图 / 苔坡嵌画；发送 / 停止按钮是一枚月白珠，深墨图标。读头全部是 `aria-hidden` 装饰，输入、附件、权限、模型与键盘行为仍归 DSH 原生控件所有。
- **日常细节**：设置行小环徽章、输入框下的 `月环观测站 / LUNAR GATE 01` 签名、4.8 秒缓慢呼吸的苔绿信标、钴蓝选择态与自定义 640×300 插件预览。所有动效遵循 `prefers-reduced-motion`。
- **轻量安装**：没有构建步骤、没有运行时依赖、没有网络字体；整个主题就是这一个本地 bundle。

## 安装

要求 DSH **`0.3.0-rc.5`**（已在 Windows 桌面版验证；`engines.dsh` 从 `^0.3.0-rc.3` 起）。主题是一个本地 bundle，**不是** npm publish 包。

```bash
git clone https://github.com/crispy-A/dsh-megastructure-theme.git
```

1. 打开 DSH → **插件 / Plugins** → **添加插件 / Add plugin**。
2. 选择刚克隆的 `dsh-megastructure-theme` 目录——即包含 `package.json` 的那一层。
3. 安装完成后主题会自动启用；若没有，打开 **设置 → 通用** 的「巨构艺术」一行并开启开关。

如果你在 DSH 对话里操作，也可以让 Agent 用 `plugin_manager.install_bundle` 指向这个目录，再确认 `include:megastructure-theme` 为启用状态。

> 这是本地目录安装：安装后请保留克隆目录，不要移动或删除它。

## 使用

- 启用时，**设置 → 通用 → 巨构艺术** 一行可看到 `使用中`、色板与开关。开关会记住你的选择。
- 主题叠在 **Dark** 外观上，所以启用时「外观」保持选中 **Dark**。
- 在「外观」中选 **Light** 或 **System** 会退出主题并恢复内置外观；选 **Dark** 则保留主题。之后仍可在「巨构艺术」行重新启用。
- 停用或卸载插件会移除主题、全幅背景与全部氛围图形，不修改 DSH 的会话数据。

## 截图

| 设置 → 通用 | 插件详情 |
|---|---|
| ![设置行：使用中徽章、苔绿开关、五色色板](docs/images/settings.jpg) | ![插件详情：新背景预览与说明](docs/images/detail.jpg) |

**Plugins 页面也沿用压暗后的绘景与侧栏氛围：**

![Plugins 页面](docs/images/plugins.jpg)

插件详情中的 640×300 单图预览（真实背景 + 矢量 composer 采样）见 [docs/preview.svg](docs/preview.svg)。

### 对话输入框 · 观测指令台

| 待命（placeholder） | 输入中（发送按钮点亮） |
|---|---|
| ![观测指令台输入框：读头、星图嵌画与暗色发送珠](docs/images/composer.jpg) | ![输入文字后月白发光的发送按钮](docs/images/composer-send.jpg) |

## 背景与设计

背景以“巨构艺术”的尺度反差为核心：几乎占满画面的环形构件，与山脊上极小的一枚月白碑标。先在即梦画布上用文生图建立构图，再用图生图把偏青的底稿推向钴蓝与苔绿；随后裁去平台标记，做像素调色，压成约 240 KB 的 WebP 内嵌进 `client.js`。

- 设计档案：[docs/DESIGN.md](docs/DESIGN.md)
- 全尺寸成图：[docs/design/background-megastructure-green.png](docs/design/background-megastructure-green.png)
- 即梦画布：[巨构艺术 · 绿谷月环](https://jimeng.jianying.com/ai-tool/ai-canvas/f38e555a-0dce-4b74-b832-727208b128ad)
- 生成记录：[docs/design/jimeng-job.json](docs/design/jimeng-job.json)

输入框的嵌画是同一即梦画布上的另一张生成：**Seedream 5.5**，21:9 / 2K（3024×1296）。它给出的星盘弧线、刻度与苔覆山脊被裁去左上角的平台标记，保存为 1600×612、约 67 KB 的 WebP，再在卡片里用墨色渐变压低对比度作为背景；细节与生成记录见 [docs/design/jimeng-job.json](docs/design/jimeng-job.json) 的 `composerInset`，原图 [composer-inset-clean.png](docs/design/composer-inset-clean.png) / [composer-inset.webp](docs/design/composer-inset.webp)。

核心色板：

| 墨蓝 | 环影 | 钴光 | 月白 | 苔绿 |
|---|---|---|---|---|
| `#070c17` | `#1c335c` | `#4f73df` | `#e9effb` | `#8fbd78` |

## 目录结构

```text
.
├─ client.js              主题实现：token 覆盖、内嵌绘景、设置行、观测指令台与 dock 签名
├─ index.js               Host 侧空实现
├─ cordis.patch.yml       bundle 插入声明
├─ package.json           包信息与 DSH bundle / client 声明
├─ icon.svg               插件图标
├─ locale/                中文 / 英文文案与插件 metadata
├─ docs/
│  ├─ DETAIL.md · DETAIL.zh.md   插件详情页（单图文档）
│  ├─ preview.svg                640×300 功能预览
│  ├─ DESIGN.md                  完整设计档案
│  ├─ images/                    设置、详情、Plugins 与输入框截图
│  └─ design/                    最终背景、指令台星图与即梦生成记录
└─ README.md
```

## 说明

- 主题目前仅提供深色版本；不修改内置主题文件，而是以 token 覆盖层方式工作。
- 界面与矢量图形为原创；会话背景由即梦 CLI 生成。参考画面的原始截图不随仓库分发。
- **AI 生成披露**：会话绘景由即梦 CLI 的 Seedream 5.0 Lite 生成（16:9 / 2K）；输入框嵌画由即梦 CLI 的 Seedream 5.5 生成（21:9 / 2K）。两张图的平台标记均已裁去，最终界面只使用处理后的成稿；完整身份与处理记录在 `docs/design/jimeng-job.json`。
- 原始 2560×1440 生成稿与未调色裁切稿留在作者工作区，仓库只包含最终成稿与公开生成记录。指令台星图从原始 3024×1296 裁去上缘 140 px 以移除 `AI生成` 标记，未再做像素调色（对比度由 CSS 墨色叠层控制）。
- 本仓库未附 `LICENSE` 文件；如需复用代码或素材，请先联系作者。

欢迎在 Issues 反馈问题，或提交 PR 改进细节。

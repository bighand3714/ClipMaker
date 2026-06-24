# 🎬 ClipMaker — 剪辑点标记工具

> **录你的游戏，打你的点，写你的文案。** 一个给游戏回顾创作者的零摩擦标记工作台。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Windows-brightgreen.svg)](https://github.com/bighand3714/ClipMaker)

---

## 这是什么

**ClipMaker** 是一个纯前端、零依赖的视频剪辑点标记工具。你在通关游戏时录制流程，实时对高光片段打点标记，导出 Markdown 表格供 Obsidian/Notion 等写作工具直接使用。

它解决一个具体痛点：**素材池 → 文案**之间那条断掉的链路。

```
🎮 玩游戏录屏  →  🏷️ ClipMaker 打点标记  →  📝 Markdown 导出  →  ✍️ 写文案/剪视频
```

## 特性

- **纯浏览器运行** — 单个 HTML 文件，双击打开即可用。不装 Node、不装 Python、不上传任何数据。
- **本地文件夹即工作区** — 基于 File System Access API，直接读写你硬盘上的视频文件夹，数据文件 `.clip-points.json` 躺在同一目录。
- **N 键速标** — 播放视频时按 `N` 瞬间创建标记，不打断播放、不弹窗。精修阶段再补齐 TAG 和描述。
- **双维度导出** — 按视频分组导出 / 按 TAG 分组导出，Markdown 表格复制即贴。
- **TAG 系统** — 哈希取色、多选 AND 过滤、右键全局重命名/删除、预设常用 TAG。
- **键盘驱动** — Space 播停、I/O 设入出点、←→ 跳5秒、[ ] 跳剪辑点、1-5 切换倍速……手不用离开键盘。
- **暗色界面** — GitHub Dark 风格配色，长时间使用不瞎眼。

## 快速上手

1. **打开工具** — 用 Chrome 115+ 或 Edge 115+ 打开 `index.html`
2. **打开文件夹** — 点击「📂 打开文件夹」，选择你放游戏录像的目录
3. **播放视频** — 点击左侧列表中的视频文件
4. **打标记** — 看到精彩内容按 `N`，标记条和列表即时更新
5. **补信息** — 双击列表中的标记项，填入 TAG、描述、结束时间（可选）
6. **导出** — 点顶部「📋 导出(按视频)」或「📋 导出(按TAG)」，粘贴到 Obsidian 开写

## 快捷键一览

| 键 | 动作 |
|---|------|
| `N` | 在当前位置创建剪辑点 |
| `Space` | 播放 / 暂停 |
| `I` | 设当前编辑剪辑点的入点 |
| `O` | 设当前编辑剪辑点的出点 |
| `←` `→` | 快退 / 快进 5 秒 |
| `Shift` + `←` `→` | 逐帧进退 |
| `[` `]` | 跳到上一个 / 下一个剪辑点 |
| `1` `2` `3` `4` `5` | 倍速 0.5× / 1× / 1.5× / 2× / 3× |
| `M` | 静音切换 |
| `F` | 全屏 |
| `Enter` | 保存当前编辑 |
| `Esc` | 取消编辑 |

## 支持的视频格式

| 格式 | 可播放 | 说明 |
|------|--------|------|
| `.mp4` `.webm` `.ogg` | ✅ 浏览器原生支持 | 推荐使用 |
| `.mov` `.avi` `.mkv` `.flv` `.wmv` `.m4v` `.ts` | ⚠️ 可列出可标记 | 播放可能受限，建议转码为 mp4 |

## 技术栈

```
index.html
  ├── HTML5      — 结构
  ├── CSS3       — 暗色主题 · CSS Grid 三栏布局
  └── ES2020     — 状态管理 · 事件驱动
       ├── File System Access API    → 读写本地文件
       ├── IndexedDB                 → 目录句柄持久化
       ├── HTMLVideoElement          → 视频播放
       └── Clipboard API             → Markdown 导出
```

零构建、零依赖、零运行时。就是一个文件。

## 数据安全

你的数据**完全留在本地**：剪辑点存在工作区文件夹的 `.clip-points.json` 里，视频文件原封不动。工具不上传任何东西——连服务器都没有。

## 项目结构

```
ClipMaker/
├── index.html           # 唯一源文件（内嵌 CSS + JS）
├── README.md
├── LICENSE
└── docs/
    ├── requirements.md  # 需求文档
    └── development.md   # 开发文档
```

## 浏览器要求

- **Chrome 115+** 或 **Edge 115+**
- 需要 File System Access API 支持（Firefox / Safari 暂不支持）

不支持的浏览器会显示横幅提示。

---

> *"先标记，后精修。打点不打岔。"*

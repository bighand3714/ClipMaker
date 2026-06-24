# 剪辑点标记工具 — 开发文档

## 1. 项目结构

```
ClipMaker/
├── index.html          ← 唯一源文件（内嵌 CSS + JS）
├── docs/
│   ├── requirements.md ← 需求文档
│   └── development.md  ← 本文档
└── .clip-points.json   ← 运行时生成（示例）
```

## 2. 技术栈

- 纯 HTML5 + CSS3 + ES2020（无构建工具、无第三方依赖）
- **File System Access API**：本地文件夹读写
- **IndexedDB**：目录句柄持久化
- **HTMLVideoElement**：视频播放
- **Clipboard API**：Markdown 导出

## 3. 架构图

```
┌─────────────────────────────────────────────────┐
│                    App Shell                     │
│  ┌─────────────┐  ┌──────────┐  ┌─────────────┐ │
│  │   Sidebar    │  │  Center  │  │ Right Panel │ │
│  │              │  │          │  │             │ │
│  │ FileList     │  │ Video    │  │ ClipEditor  │ │
│  │ FileSearch   │  │ Player   │  │ ClipList    │ │
│  │              │  │ Timeline │  │ TagCloud    │ │
│  └─────────────┘  │ Strip    │  └─────────────┘ │
│                    └──────────┘                  │
│  ┌─────────────────────────────────────────────┐│
│  │              StatusBar                       ││
│  └─────────────────────────────────────────────┘│
└─────────────────────────────────────────────────┘

                    Data Layer
  ┌──────────────────────────────────────────────┐
  │  AppState (single source of truth)            │
  │  ├── directoryHandle: FileSystemDirectoryHandle│
  │  ├── currentVideoName: string                  │
  │  ├── clipData: { [videoName]: Clip[] }         │
  │  ├── editingClipId: string | null              │
  │  ├── editingClipDirty: boolean                 │
  │  ├── activeTags: Set<string>                   │
  │  └── globalClipCounter: number                 │
  └──────────────────────────────────────────────┘
                    │
  ┌──────────────────────────────────────────────┐
  │  I/O Layer                                    │
  │  ├── openDirectory() → FSAA showDirectoryPicker│
  │  ├── loadClipData() → read .clip-points.json  │
  │  ├── saveClipData() → write .clip-points.json │
  │  ├── renameVideo() → FSAA move()              │
  │  ├── persistHandle() → IndexedDB              │
  │  └── restoreHandle() → IndexedDB              │
  └──────────────────────────────────────────────┘
```

## 4. 数据模型

```javascript
// ClipPoint
{
  id: string,           // UUID v4
  name: string,         // "标记01 01:23" (自动生成) 或用户自定义
  startTime: number,    // 秒（浮点，毫秒精度）
  endTime: number|null, // 秒（浮点）或 null
  tags: string[],       // 去重、去首尾空格
  description: string   // 多行文本
}

// ClipData (.clip-points.json)
{
  version: 1,
  videos: {
    "超银-流程.mp4": {
      clips: [ ClipPoint, ClipPoint, ... ]
    },
    "生存恐惧-流程.mp4": {
      clips: [ ClipPoint, ... ]
    }
  }
}
```

## 5. 模块拆分（JS 内部）

| 模块 | 职责 | 关键函数 |
|------|------|----------|
| `FS.js` | 文件系统操作 | `openDir()`, `loadClipData()`, `saveClipData()`, `renameFile()`, `persistHandle()`, `restoreHandle()` |
| `State.js` | 全局状态管理 | `getState()`, `setState()`, `subscribe()` |
| `Player.js` | 视频播放控制 | `loadVideo()`, `play()`, `pause()`, `seek()`, `setSpeed()`, `getCurrentTime()` |
| `Sidebar.js` | 左侧文件列表 | `renderFileList()`, `handleRename()`, `handleSearch()` |
| `Timeline.js` | 时间标记条 | `renderMarkers()`, `handleMarkerClick()` |
| `ClipEditor.js` | 右侧编辑器表单 | `expand()`, `collapse()`, `handleSave()`, `handleCancel()`, `validate()` |
| `ClipList.js` | 右侧剪辑点列表 | `renderList()`, `handleClick()`, `handleDoubleClick()`, `handleDelete()`, `filterByTags()` |
| `TagCloud.js` | TAG 云面板 | `renderCloud()`, `addTag()`, `renameTag()`, `deleteTag()`, `toggleFilterTag()` |
| `Export.js` | Markdown 导出 | `exportByVideo()`, `exportByTag()` |
| `Keyboard.js` | 快捷键绑定 | `registerShortcuts()`, `handleKeydown()` |
| `AutoSave.js` | 自动保存调度 | `scheduleSave()`, debounce 300ms |
| `UI.js` | 通用 UI 工具 | `formatTime()`, `generateUUID()`, `tagColor()`, `showConfirm()`, `showToast()` |

## 6. 关键交互流程

### 6.1 打开工作区

```
用户点击 [📂 打开文件夹]
  → showDirectoryPicker({ mode: 'readwrite' })
  → 遍历 entries，筛选视频文件
  → 检查是否存在 .clip-points.json → 有则读取，无则创建空模板
  → 更新 State
  → 渲染 Sidebar / ClipList / TagCloud
  → 选中第一个视频 → 加载到 Player
  → persistHandle() 存入 IndexedDB
```

### 6.2 快速标记（N 键）

```
用户按 N
  → Player.getCurrentTime()
  → 生成 name = `标记${++globalCounter} ${formatTime(currentTime)}`
  → 创建 ClipPoint { id: uuid, name, startTime, endTime: null, tags: [], description: "" }
  → 添加到 State.clipData[currentVideo].clips
  → scheduleSave()
  → 刷新 Timeline markers
  → 刷新 ClipList（新行高亮闪烁）
```

### 6.3 精修剪辑点

```
用户双击列表项（或点击编辑按钮）
  → 如 editor 已展开且 dirty → 自动保存当前编辑项
  → 加载目标 ClipPoint 到表单
  → expand() 编辑器
  → 用户修改字段（名称/TAG/描述/endTime）
  → 用户 Enter → validate() → 更新 State → scheduleSave() → 刷新 Timeline/ClipList/TagCloud
  → 用户 Esc → 恢复原值 → collapse()
```

### 6.4 切换视频

```
用户点击侧栏另一个视频
  → 如 editor dirty → showConfirm("是否保存？")
    → 保存 → 保存当前剪辑点 → 切换
    → 放弃 → 直接切换
    → 取消切换 → 停在当前视频
  → 切换 currentVideoName
  → loadVideo(新视频)
  → 刷新 ClipList（显示新视频的剪辑点）
  → 刷新 Timeline markers
  → collapse 编辑器
```

### 6.5 TAG 重命名

```
用户右键 TAG → 点击"重命名"
  → 弹出输入框，预填旧名
  → 用户输入新名 → 回车确认
  → 遍历所有视频的所有剪辑点，将 tags 中的旧名替换为新名
  → 更新 State
  → scheduleSave()
  → 刷新 TagCloud / ClipList / Timeline
```

### 6.6 Markdown 导出

```
用户点击 [📋 导出(按视频)]
  → 遍历 State.clipData
  → 每个视频生成 ## 标题 + Markdown 表格
  → 拼接所有分组
  → navigator.clipboard.writeText()
  → showToast("已复制到剪贴板")
```

## 7. CSS 布局方案

- 使用 CSS Grid 实现三栏布局
- `grid-template-columns: 260px 1fr 380px`
- 右侧面板内使用 Flexbox 纵向排列：编辑器（可变高）、列表（flex:1 可滚动）、TAG 云（固定高 ~180px 可滚动）
- 暗色主题，参照 GitHub Dark 配色
- 编辑器折叠/展开通过 `max-height` + `overflow: hidden` transition 实现

## 8. 错误处理策略

| 场景 | 处理方式 |
|------|----------|
| 用户拒绝文件夹权限 | 显示欢迎界面"请选择一个包含视频的文件夹开始" |
| 浏览器不支持 FSAA | 顶部显示横幅"请使用 Chrome 或 Edge 浏览器" |
| `.clip-points.json` 格式损坏 | 提示"数据文件损坏，是否备份后重建？" |
| 视频文件已被删除 | 列表中标红 + 提示"文件已不存在"，剪辑点数据保留 |
| IndexedDB 不可用 | 降级为每次手动选择文件夹，功能不受影响 |
| 写入文件失败 | Toast 提示"保存失败：{错误信息}，将在 5 秒后重试" |

## 9. 性能考量

- 剪辑点列表使用虚拟滚动（若单视频超过 100 个剪辑点）
- 视频文件列表使用 DocumentFragment 批量插入 DOM
- saveClipData 使用 300ms 防抖，避免频繁磁盘 I/O
- TAG 颜色哈希结果缓存，避免重复计算

## 10. 验证清单

| # | 验证项 | 对应需求 |
|---|--------|----------|
| 1 | 打开包含 mp4 视频的文件夹，左侧列出所有视频 | FR-02.1 |
| 2 | 双击文件名改名，JSON 数据 key 同步更新 | FR-02.4 |
| 3 | .avi 文件标灰 + 提示 | FR-02.6 |
| 4 | 播放视频，按 N 创建标记，观察到标记条出现新点 | FR-08.1 |
| 5 | 连续按 N 5 次，列表出现 5 个自动命名的剪辑点 | FR-08.1 |
| 6 | 双击剪辑点，编辑器展开，修改名称后 Enter 保存 | FR-08.2 |
| 7 | 按 I/O 修改入点/出点，值正确更新 | FR-04.3 |
| 8 | endTime < startTime 时，保存被拒绝 | FR-04.2 |
| 9 | 单击列表行，视频跳转到对应位置 | FR-05.3 |
| 10 | 点击 TAG 过滤列表，多选 AND 逻辑正确 | FR-06.4 |
| 11 | 右键 TAG 重命名，所有剪辑点同步更新 | FR-06.5 |
| 12 | 删除被引用的 TAG，弹出警告 | FR-06.5 |
| 13 | 关闭页面重新打开同一文件夹，数据完整加载 | FR-11.1 |
| 14 | 导出 Markdown（按视频），粘贴到 Obsidian 格式正确 | FR-12.1 |
| 15 | 导出 Markdown（按 TAG），粘贴到 Obsidian 格式正确 | FR-12.2 |
| 16 | 按 Space 播放/暂停，按 1-4 切换倍速 | FR-07 |

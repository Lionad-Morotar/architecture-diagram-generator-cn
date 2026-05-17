---
name: architecture-diagram
description: 创建精美的深色主题架构图，输出为独立的 HTML+SVG 文件。当用户需要系统架构、基础设施、云架构、安全架构或网络拓扑图时使用。
---

# Architecture Diagram Skill

创建专业的技术架构图，输出为内联 SVG 图形和 CSS 样式的独立 HTML 文件。

> **版本 1.1** · MIT 许可证 · 由 [Cocoon AI](mailto:hello@cocoon-ai.com) 编写

## 设计系统

### 色彩调色板

根据组件类型使用以下语义化颜色：

| 组件类型 | 填充色 (rgba) | 描边色 |
|---------------|-------------|--------|
| Frontend | `rgba(8, 51, 68, 0.4)` | `#22d3ee` (cyan-400) |
| Backend | `rgba(6, 78, 59, 0.4)` | `#34d399` (emerald-400) |
| Database | `rgba(76, 29, 149, 0.4)` | `#a78bfa` (violet-400) |
| AWS/Cloud | `rgba(120, 53, 15, 0.3)` | `#fbbf24` (amber-400) |
| Security | `rgba(136, 19, 55, 0.4)` | `#fb7185` (rose-400) |
| Message Bus | `rgba(251, 146, 60, 0.3)` | `#fb923c` (orange-400) |
| External/Generic | `rgba(30, 41, 59, 0.5)` | `#94a3b8` (slate-400) |

### 字体排版

所有文本使用 JetBrains Mono（等宽字体，技术美学风格）：
```html
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
```

字体大小：组件名称 12px，副标签 9px，注释 8px，微型标签 7px。

### 视觉元素

**背景：** `#020617` (slate-950)，带细微网格纹理：
```svg
<pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
  <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#1e293b" stroke-width="0.5"/>
</pattern>
```

**组件框：** 圆角矩形（`rx="6"`），1.5px 描边，半透明填充。

**安全组：** 虚线描边（`stroke-dasharray="4,4"`），透明填充，玫瑰色。

**区域边界：** 较大的虚线描边（`stroke-dasharray="8,4"`），琥珀色，`rx="12"`。

**箭头：** 使用 SVG marker 定义箭头：
```svg
<marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
  <polygon points="0 0, 10 3.5, 0 7" fill="#64748b" />
</marker>
```

**箭头绘制层级：** 在 SVG 中尽早绘制连接箭头（在背景网格之后），使其渲染在组件框的后面。SVG 元素按文档顺序绘制，因此先绘制的箭头会出现在后绘制的形状之后。

**透明填充下的箭头遮罩：** 由于组件框使用半透明填充（`rgba(..., 0.4)`），其后面的箭头会透出来。要完全遮住箭头，需在绘制半透明样式矩形之前，先在相同位置绘制一个不透明的背景矩形（例如 `fill="#0f172a"`）：
```svg
<!-- 不透明背景遮罩箭头 -->
<rect x="X" y="Y" width="W" height="H" rx="6" fill="#0f172a"/>
<!-- 上层样式组件 -->
<rect x="X" y="Y" width="W" height="H" rx="6" fill="rgba(76, 29, 149, 0.4)" stroke="#a78bfa" stroke-width="1.5"/>
```

**认证/安全流程：** 玫瑰色虚线（`#fb7185`）。

**消息总线 / 事件总线：** 服务之间的小型连接器元素。使用橙色（`#fb923c` 描边，`rgba(251, 146, 60, 0.3)` 填充）：
```svg
<rect x="X" y="Y" width="120" height="20" rx="4" fill="rgba(251, 146, 60, 0.3)" stroke="#fb923c" stroke-width="1"/>
<text x="CENTER_X" y="Y+14" fill="#fb923c" font-size="7" text-anchor="middle">Kafka / RabbitMQ</text>
```

### 间距规则

**关键：** 垂直堆叠组件时，确保适当的间距以避免重叠：

- **标准组件高度：** 服务类 60px，较大组件 80-120px
- **组件间最小垂直间距：** 40px
- **内联连接器（消息总线）：** 放置在组件之间的间距中，不要重叠

**垂直布局示例：**
```
组件 A: y=70,  height=60  → 底边在 y=130
间距:       y=130 到 y=170   → 40px 间距，总线放置在 y=140（高 20px）
组件 B: y=170, height=60  → 底边在 y=230
```

**错误：** 组件 B 从 y=170 开始时，消息总线放在 y=160（导致重叠）
**正确：** 消息总线放在 y=140，居中于 40px 间距中（y=130 到 y=170）

### 图例放置

**关键：** 图例必须放在所有边界框（区域边界、集群边界、安全组）之外。

- 计算所有边界框的结束位置（y 坐标 + 高度）
- 图例至少放在最低边界下方 20px 处
- 如有需要，扩展 SVG viewBox 高度以容纳图例

**示例：**
```
Kubernetes 集群: y=30, height=460 → 底边在 y=490
图例起始位置: y=510 或更低
SVG viewBox 高度: 至少 560 才能容纳图例
```

**错误：** 图例放在 y=470，位于底边为 y=490 的集群边界内
**正确：** 图例放在 y=510，位于集群边界下方，viewBox 高度已扩展

### 布局结构

1. **页头** - 带脉冲圆点指示器的标题、副标题和导出工具栏
2. **主 SVG 图表** - 包含在圆角边框卡片中
3. **摘要卡片** - 图表下方 3 张关键信息卡片的网格
4. **页脚** - 简洁的元数据行

### 导出工具栏（内置）

每张图在页头配有一个不显眼的 `⋯` 切换按钮。点击后展开三个按钮 — 📋 复制（高分辨率 PNG 到剪贴板，缩放比例 2）、🖼️ PNG（高分辨率 PNG 下载）、📄 PDF（通过 jsPDF 将 PNG 嵌入单页 PDF）。工具栏默认折叠回图标，不会干扰图表。三种格式共用同一个 html2canvas 截图（排除工具栏，内容周围留 32px 内边距），因此 PDF 保持深色主题，无需经过浏览器的打印对话框。

生成新图表时，保持模板中的以下内容不变：
- `<head>` 中的两个 CDN 脚本（固定版本，含子资源完整性哈希和 `crossorigin="anonymous"`）：
  - `https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js` — `integrity="sha384-ZZ1pncU3bQe8y31yfZdMFdSpttDoPmOZg2wguVK9almUodir1PghgT0eY7Mrty8H"`
  - `https://cdn.jsdelivr.net/npm/jspdf@2.5.2/dist/jspdf.umd.min.js` — `integrity="sha384-en/ztfPSRkGfME4KIm05joYXynqzUgbsG5nMrj/xEFAHXkeZfO3yMK8QQ+mP7p1/"`
  - SRI 确保生成的图表在 CDN 遭到入侵时具备防篡改保护。不要修改哈希值；如果版本升级，必须重新计算新哈希。
- 最外层 `.container` div 上的 `id="report-container"`（这是截图捕获的目标）
- `.toolbar` 标记，包含 `.toolbar-actions`（默认折叠）和 `.toolbar-toggle`（`⋯` 按钮）
- `.toolbar` CSS + `@media print { .toolbar { display: none !important; } }`
- `</body>` 之前的 `copyAsImage()`、`downloadPNG()` 和 `downloadPDF()` 脚本，均使用 `getBoundingClientRect()` + `html2canvas(document.body, { x, y, width, height, ignoreElements })` 来精确捕获带余量的矩形区域，排除工具栏

注意事项：剪贴板 API 需要用户手势和安全上下文（https/file/localhost）。SVG `<foreignObject>` 在 html2canvas 中渲染不一致 — 请使用纯 `<svg>` 形状和 `<text>`。如需更高分辨率输出，可将 `scale: 2` 提升至 `3` 或 `4`。

### 组件框模式

```svg
<rect x="X" y="Y" width="W" height="H" rx="6" fill="FILL_COLOR" stroke="STROKE_COLOR" stroke-width="1.5"/>
<text x="CENTER_X" y="Y+20" fill="white" font-size="11" font-weight="600" text-anchor="middle">LABEL</text>
<text x="CENTER_X" y="Y+36" fill="#94a3b8" font-size="9" text-anchor="middle">sublabel</text>
```

### 信息卡片模式

```html
<div class="card">
  <div class="card-header">
    <div class="card-dot COLOR"></div>
    <h3>Title</h3>
  </div>
  <ul>
    <li>• Item one</li>
    <li>• Item two</li>
  </ul>
</div>
```

## 模板

复制并自定义 `resources/template.html` 中的模板。主要自定义点：

1. 更新 `<title>` 和页头文本
2. 如有需要修改 SVG viewBox 尺寸（默认：`1000 x 680`）
3. 添加/删除/调整组件框位置
4. 在组件之间绘制连接箭头
5. 更新三张摘要卡片
6. 更新页脚元数据

## 输出

始终生成一个独立的 `.html` 文件，包含：
- 内嵌 CSS（除 Google Fonts 外无外部样式表）
- 内联 SVG（无外部图片）
- 无需 JavaScript（纯 CSS 动画）

该文件在任意现代浏览器中直接打开即可正确渲染。导出工具栏使用两个 CDN 脚本（html2canvas 和 jsPDF）— 无其他 JavaScript 依赖。

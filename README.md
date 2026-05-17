# Architecture Diagram Generator

**需要一张架构图？让 AI 帮你生成。**

在 [Claude.ai](https://claude.ai) 上使用这个专用 skill，几秒钟内生成专业的架构图。描述你的系统，Claude 就会创建一个精美的深色主题图表，以独立的 HTML 文件呈现，可在任何浏览器中打开。

- **无需设计技能** — 只需用自然语言描述你的架构
- **快速迭代** — 让 Claude 添加组件、更改布局或更新样式
- **轻松分享** — 输出为单个 HTML 文件，无需安装任何软件
- **内置导出** — 每张图表都自带复制 / PNG / PDF 按钮

![Version](https://img.shields.io/badge/version-1.1-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Claude](https://img.shields.io/badge/Claude-Skill-orange)

## 🚀 快速开始（3 步）

### 第 1 步：安装 Skill

> ⚠️ 适用于 Free、Pro、Max、Team 和 Enterprise 计划（需先在 **Settings → Capabilities** 中启用 Code Execution）

1. 下载 [`architecture-diagram.zip`](architecture-diagram.zip)
2. 进入 [claude.ai](https://claude.ai) → **Customize** → **Skills**
3. 点击 **+** 按钮 → **+ Create skill** → **Upload a skill**，然后上传 zip 文件
4. 开启该 skill

📚 需要帮助？请参阅下方的[完整安装指南](#-installation)。

### 第 2 步：准备架构描述文本

你只需要一段关于系统的文字描述，选择以下任意方式：

**方式 A：让 AI 分析你的代码库**

在 Cursor、Claude Code、Windsurf 或 ChatGPT 中打开你的代码并询问：

```
Analyze this codebase and describe the architecture. Include all major
components, how they connect, what technologies they use, and any cloud
services or integrations. Format as a list for an architecture diagram.
```

**方式 B：自己编写**

列出你的组件及它们之间的连接关系：

```
- React frontend talking to a Node.js API
- PostgreSQL database
- Redis for caching
- Hosted on AWS with CloudFront CDN
```

**方式 C：请求一个典型架构**

没有具体系统？让 Claude 提供一个起点：

```
What's a typical architecture for a SaaS application?
```

### 第 3 步：让 Claude 使用 Skill 生成图表

将第 2 步的输出粘贴到 [Claude](https://claude.ai) 中（已安装 Architecture Diagram Generator skill）：

```
Use your architecture diagram skill to create an architecture diagram from this description:

[PASTE YOUR ARCHITECTURE DESCRIPTION HERE]
```

完成！Claude 会生成一个精美的 HTML 文件，你可以在任何浏览器中打开。

之后！你可以通过对话持续迭代。告诉 Claude：请更新 XYZ，即可看到图表实时更新。你也可以让 Claude 修复图表中的任何问题。

---

### 常见场景示例提示词

**Web 应用：**

```
Create an architecture diagram for a web application with:
- React frontend
- Node.js/Express API
- PostgreSQL database
- Redis cache
- JWT authentication
```

**AWS 无服务器：**

```
Create an architecture diagram showing:
- CloudFront CDN
- API Gateway
- Lambda functions (Node.js)
- DynamoDB
- S3 for static assets
- Cognito for auth
```

**微服务：**

```
Create an architecture diagram for a microservices system with:
- React web app and mobile clients
- Kong API Gateway
- User Service (Go), Order Service (Java), Product Service (Python)
- PostgreSQL, MongoDB, and Elasticsearch databases
- Kafka for event streaming
- Kubernetes orchestration
```

---

## 📸 示例

### Web 应用（React + Node.js + PostgreSQL）

![Web App Architecture](examples/images/web-app.png)

### AWS 无服务器（Lambda + API Gateway + DynamoDB）

![AWS Serverless Architecture](examples/images/aws-serverless.png)

### 微服务（Kubernetes + API Gateway）

![Microservices Architecture](examples/images/microservices.png)

## 📤 导出图表

在任何现代浏览器中打开 HTML 文件，使用顶部工具栏：

- **📋 Copy** — 复制高分辨率 PNG 到剪贴板，直接粘贴到 Slides、Docs 或 Slack
- **🖼️ PNG** — 下载高分辨率 PNG 文件（适合幻灯片和截图）
- **📄 PDF** — 下载保留深色主题的 PDF 文件

无需安装。无需命令行。打开文件点击即可。

## ✨ 特性

- **精美深色主题** — Slate-950 背景色搭配细微网格图案
- **语义化配色** — 前端、后端、数据库、云服务和安全组件使用一致的颜色方案
- **自包含输出** — 单个 HTML 文件，内嵌 CSS 和内联 SVG
- **兼容所有浏览器** — 无需安装，直接打开文件
- **专业排版** — JetBrains Mono 字体呈现技术美感
- **智能分层** — 箭头在组件方框下层清晰渲染

## 🎨 调色板

| 组件类型 | 颜色   | 用途                               |
| -------- | ------ | ---------------------------------- |
| 前端     | 青色   | 客户端应用、UI、边缘设备           |
| 后端     | 翡翠绿 | 服务器、API、服务                  |
| 数据库   | 紫色   | 数据库、存储、AI/ML                |
| 云服务   | 琥珀色 | 云服务、基础设施                   |
| 安全     | 玫瑰色 | 认证、安全组、加密                 |
| 外部     | 石板色 | 通用组件、外部系统                 |

## 📦 安装

> ⚠️ **适用于：** Free、Pro、Max、Team 和 Enterprise 计划
>
> **前提条件：** 必须先启用 Code Execution 才能上传自定义 skill：
> - Free / Pro / Max — 在 **Settings → Capabilities** 中开启
> - Team / Enterprise — 管理员在 **Organization settings → Skills** 中启用

> 📚 **Claude Skills 新手？** 查看官方指南：[Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Claude.ai（推荐）

1. 下载 [`architecture-diagram.zip`](architecture-diagram.zip)
2. 进入 **Customize** → **Skills**
3. 点击 **+** 按钮，然后选择 **+ Create skill**，再选择 **Upload a skill**
4. 选择 zip 文件并开启该 skill

### Claude.ai 项目（替代方式）

1. 在你的 Claude.ai 项目中，将 [`architecture-diagram.zip`](architecture-diagram.zip) 上传到 Project Knowledge

### Claude Code CLI

解压到你的 skills 目录：

```bash
# Global skills
unzip architecture-diagram.zip -d ~/.claude/skills/

# Or project-local
unzip architecture-diagram.zip -d ./.claude/skills/
```

### 手动安装

确保以下两个文件可被 Claude 访问：

```
architecture-diagram/
├── SKILL.md              # Skill instructions
└── resources/
    └── template.html     # Base template
```

## 💾 输出

Claude 生成一个自包含的 HTML 文件，你可以：

- 在任何浏览器中直接打开
- 与团队成员分享（直接发送文件！）
- 嵌入到文档中
- 打印或导出为 PDF
- 部署到任何静态网站

## 📐 输出内容

每张生成的图表包含：

1. **标题栏** — 项目标题及动态状态指示器
2. **主图表** — 包含所有组件和连接关系的 SVG
3. **摘要卡片** — 3 张信息卡片展示关键细节
4. **页脚** — 项目元数据

## 🛠 自定义

该 skill 使用一致的设计系统，Claude 会根据你的描述自动调整：

- **布局** — 基于系统数据流定位组件
- **连接** — 箭头展示数据流向和关系
- **标签** — 协议、端口和注解
- **分组** — 安全组、云区域、限界上下文

## 📄 输出示例

生成的 HTML 结构：

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- Embedded styles, Google Fonts -->
  </head>
  <body>
    <div class="container">
      <div class="header"><!-- Title --></div>
      <div class="diagram-container">
        <svg><!-- Architecture diagram --></svg>
      </div>
      <div class="cards"><!-- Summary cards --></div>
      <p class="footer"><!-- Metadata --></p>
    </div>
  </body>
</html>
```

## 🔧 技术细节

- **SVG viewBox：** 通常为 1000-1100px 宽，响应式缩放
- **字体：** JetBrains Mono（从 Google Fonts 加载）
- **背景色：** `#020617`，搭配 40px 网格图案
- **Z 轴排序：** 箭头先绘制，被组件透明填充下方的不透明背景遮罩

## 📄 姊妹 skill

用于按时间顺序展开的步骤化工作流 — 审批流程、运维手册、自动化管线，请使用 [process-flow-diagram-generator](https://github.com/Cocoon-AI/process-flow-diagram-generator) — 相同的设计语言，不同的图形表达。

## 📝 许可证

MIT License — 可自由使用、修改和分发。

## 👥 贡献

欢迎提出建议和改进！你可以：

- 提交 issue 报告 bug 或功能需求
- 提交 PR 进行增强
- 分享你生成的图表

## 📬 联系方式

**Cocoon AI**
📧 hello@cocoon-ai.com

---

Made with ❤️ by [Cocoon AI](https://cocoon-ai.com)

---
name: wechat-publisher-personal
description: WeChat Publisher Personal — 微信公众号发布工具，将 Markdown 文章通过 wenyan-cli 渲染精美排版后发布到微信公众号草稿箱。自建服务器代理解决 IP 白名单问题，数据完全自主可控。
metadata:
  {
    "openclaw":
      {
        "emoji": "✍️",
        "requires": { "bins": ["node", "npx", "python3"] },
        "primaryEnv": "WECHAT_APP_ID",
      },
  }
---

# 微信公众号发布工具（个人版）

将 Markdown 文章通过 **wenyan-cli** 渲染为精美排版，自动发布到**微信公众号草稿箱**。无需依赖第三方 SaaS 平台，数据完全自主可控。

> 下文中 `{baseDir}` 表示本项目根目录的绝对路径。

## 核心特性

- 📝 **Markdown → 精美排版** — 通过 wenyan-cli 渲染，支持多种主题
- 📤 **一键发布草稿箱** — 自动上传图片、设置封面、创建草稿
- 🖥️ **Server 代理模式** — 无固定公网 IP 也能使用微信 API
- 🎨 **多主题支持** — GitHub、Elegant、Dark 等多种排版风格
- 🔒 **数据自主可控** — 不依赖任何第三方 SaaS，凭证本地存储

## 与 agent-publisher 的区别

| 特性 | agent-publisher (SaaS版) | wechat-publisher-personal (个人版) |
|------|--------------------------|----------------------------------|
| 部署方式 | 使用共享后端服务 | 用户自己的服务器 |
| 数据存储 | 后端数据库 | 本地文件 + 微信平台 |
| 用户管理 | 多用户、邮箱注册 | 单用户、直接使用 |
| AI 生成 | 内置 AI Agent 生成内容 | 用户自己写 / AI 辅助编写 |
| 依赖 | Python + 后端 API | Node.js (wenyan-cli) + Python 脚本 |
| IP 白名单 | 共享服务器 IP | 用户自己服务器的公网 IP |

## Prerequisites

1. **Node.js** >= 18（运行 wenyan-cli）
2. **Python** >= 3.10 + `httpx`（`pip install httpx`）
3. **微信公众号** 的 AppID 和 AppSecret
4. **一台有固定公网 IP 的服务器**（用作微信 API 代理；本地有固定 IP 可跳过）

---

## 快速开始

### Step 1: 安装 wenyan-cli

```bash
npm install -g @wenyan-md/cli
wenyan --help  # 验证安装
```

### Step 2: 获取 AppID 和 AppSecret

1. 登录 [微信开发者平台](https://developers.weixin.qq.com/console/product/mp)
2. 进入 "我的业务与服务" → "公众号" → "基础信息"
3. 复制 **AppID**
4. 点击 AppSecret 旁的 "重置" 生成新密钥（⚠️ 仅显示一次，立即保存！）

### Step 3: 配置环境变量

将凭证写入 `~/.bashrc` 或 `~/.zshrc`：

```bash
export WECHAT_APP_ID="your_wechat_app_id"
export WECHAT_APP_SECRET="your_wechat_app_secret"
```

### Step 4: 配置 IP 白名单

根据你的网络情况选择一种模式：

#### 模式 A: 本地模式（有固定公网 IP）

1. 获取公网 IP：`curl ifconfig.me`
2. 微信开发者平台 → "API IP白名单" → "编辑" → 添加 IP

#### 模式 B: Server 模式（推荐，无固定 IP 时使用）

在云服务器上部署 wenyan server 作为代理：

```bash
python3 {baseDir}/scripts/wechat_publish.py setup-server --host your_server_ip
```

按交互指引完成后，在本地设置：

```bash
export WENYAN_SERVER="http://your_server_ip:7788"
export WENYAN_API_KEY="your_api_key"
```

### Step 5: 发布第一篇文章

准备 Markdown 文件（顶部需包含 frontmatter）：

```markdown
---
title: 我的第一篇文章
cover: ./cover.jpg
author: 你的名字
---

正文内容...
```

执行发布：

```bash
python3 {baseDir}/scripts/wechat_publish.py publish article.md
```

---

## 命令速查

| 命令 | 功能 |
|------|------|
| `publish <files...>` | 发布 Markdown 到微信草稿箱 |
| `render <file>` | 渲染 Markdown 为 HTML（仅预览） |
| `themes` | 列出可用渲染主题 |
| `check` | 检查环境配置 |
| `server-status` | 检查 wenyan server 连接 |
| `setup-server --host <ip>` | 交互式部署 wenyan server |

所有命令通过 `python3 {baseDir}/scripts/wechat_publish.py <command>` 执行。

---

## 命令详解

### publish — 发布文章

```bash
# 基本发布
python3 {baseDir}/scripts/wechat_publish.py publish article.md

# 指定主题
python3 {baseDir}/scripts/wechat_publish.py publish article.md --theme elegant

# 通过 Server 模式发布
python3 {baseDir}/scripts/wechat_publish.py publish article.md --server http://your_server:7788 --api-key your_key

# 批量发布
python3 {baseDir}/scripts/wechat_publish.py publish article1.md article2.md article3.md
```

**参数：**
- `files` — 一个或多个 Markdown 文件路径（必填）
- `--theme, -t` — 渲染主题，默认 `github`
- `--server` — wenyan server URL，也可通过 `WENYAN_SERVER` 环境变量设置
- `--api-key` — wenyan server API Key，也可通过 `WENYAN_API_KEY` 环境变量设置

### render — 渲染预览

```bash
# 输出到终端
python3 {baseDir}/scripts/wechat_publish.py render article.md

# 保存到文件
python3 {baseDir}/scripts/wechat_publish.py render article.md --output preview.html --theme elegant
```

**参数：**
- `file` — Markdown 文件路径（必填，单个文件）
- `--theme, -t` — 渲染主题
- `--output, -o` — 输出 HTML 文件路径
- `--server` / `--api-key` — Server 模式参数

### themes — 主题管理

```bash
python3 {baseDir}/scripts/wechat_publish.py themes
```

内置主题：`github`（默认）、`elegant`、`dark`、`condensed`、`default` 等。

### check — 配置检查

```bash
python3 {baseDir}/scripts/wechat_publish.py check
```

检查项：wenyan-cli 安装状态、Node.js、环境变量、Token 缓存、IP 白名单提示。

### server-status — Server 状态

```bash
python3 {baseDir}/scripts/wechat_publish.py server-status
python3 {baseDir}/scripts/wechat_publish.py server-status --server http://your_server:7788
```

### setup-server — 部署 Server

```bash
python3 {baseDir}/scripts/wechat_publish.py setup-server --host your_server_ip
```

交互式引导：安装 Node.js、wenyan-cli，启动 server，配置白名单。

也可直接在服务器上运行一键部署脚本：

```bash
bash {baseDir}/scripts/setup_server.sh
```

---

## Environment Variables

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `WECHAT_APP_ID` | 微信公众号 AppID | — （必填） |
| `WECHAT_APP_SECRET` | 微信公众号 AppSecret | — （必填） |
| `WENYAN_SERVER` | wenyan server URL（Server 模式） | — |
| `WENYAN_API_KEY` | wenyan server API Key（Server 模式） | — |
| `WENYAN_THEME` | 默认渲染主题 | `github` |

---

## Markdown 文件格式

每篇文章顶部必须包含 YAML frontmatter：

```yaml
---
title: 文章标题（必填）
cover: 封面图路径或URL（推荐）
author: 作者名（可选）
source_url: 原文链接（可选）
---
```

### 图片处理

| 类型 | 写法 | 处理方式 |
|------|------|----------|
| 本地图片 | `![alt](./images/photo.jpg)` | 自动上传到微信图床 |
| 网络图片 | `![alt](https://example.com/photo.jpg)` | 自动下载后上传 |
| 封面图 | frontmatter `cover` 字段 | 上传为永久素材 |

- 封面图建议尺寸：**900×383**（2.35:1 比例）
- 未指定封面图时，脚本会自动生成占位封面

---

## 文章写作规范

AI 辅助撰写微信公众号文章时，**必须严格遵守**以下规范，确保产出专业、美观、可读性强的高质量内容。

### 1. 行文思路先行

动笔前必须先明确文章的整体行文思路，包括：

- **核心论点** — 这篇文章要传达什么？读者看完能获得什么？
- **逻辑主线** — 各段落之间的递进关系或并列关系
- **目标读者** — 面向谁写？技术人员、产品经理还是普通读者？

> 写作顺序：确定主题 → 拟定大纲 → 撰写正文 → 润色配图

### 2. 开头必须有简要总结

文章开头（第一段或前两段）必须对全文进行**高度凝练的概括**，让读者在 10 秒内了解文章核心价值。

- 用 2~3 句话交代背景 + 核心观点 + 阅读收益
- 避免冗长的铺垫和废话式开场（如"随着科技的发展……"）
- 可以用一个引人入胜的问题、数据或场景作为引子

**示例：**
> 生产环境的内存泄漏排查往往令人头疼。本文分享一套经过实战验证的排查方法论，从现象识别到根因定位，帮你在 30 分钟内锁定问题。

### 3. 根据文字数量适当配图

文章必须根据篇幅穿插配图，提升美观度和可读性：

| 文章字数 | 建议配图数量 | 配图策略 |
|----------|-------------|----------|
| 500~1000 字 | 1~2 张 | 封面图 + 1 张正文配图 |
| 1000~2000 字 | 2~4 张 | 每 400~600 字穿插 1 张 |
| 2000~3000 字 | 4~6 张 | 每个核心段落配 1 张 |
| 3000 字以上 | 6~8 张 | 每个章节至少 1 张，关键论点配图强化 |

**配图原则：**

- **语境贴合** — 配图必须与上下文内容紧密相关，不要放无关的装饰图
- **位置合理** — 图片放在对应段落之后，起到"视觉休息"和"内容强化"的双重作用
- **风格统一** — 全文配图的色调、风格保持一致，避免视觉跳跃
- **优先使用** — 流程图、架构图、数据图表、对比图等信息量高的图片
- **alt 文本** — 每张图必须填写有意义的 alt 描述，格式：`![具体描述](图片路径)`

### 4. 消除 AI 写作痕迹

这是**最重要**的要求。文章读起来必须像一位资深从业者的亲笔之作，而非 AI 生成内容：

**❌ 必须避免的 AI 痕迹：**

- 不要使用"首先…其次…最后…"的机械三段式
- 不要使用"值得注意的是""需要指出的是""总而言之"等套话
- 不要使用"在当今…的时代""随着…的快速发展"等万能开头
- 不要每段都用相同的句式结构（如每段都以"我们可以…"开头）
- 不要过度使用"非常""极其""至关重要"等空泛的强调词
- 不要在结尾写"总结"章节后重复一遍全文要点
- 不要使用 emoji 堆砌（如"🚀🔥💡"连续出现）

**✅ 应该呈现的写作风格：**

- 用**具体案例和数据**代替抽象描述（"QPS 从 1200 提升到 8500" 而非 "性能大幅提升"）
- 句式长短交错，有节奏感；适当使用短句制造停顿
- 用**个人经验视角**叙述（"我们团队踩过这个坑" "实测下来发现"）
- 段落之间用**自然过渡**衔接，而非生硬的连接词
- 可以适当表达主观判断和态度（"我个人更推荐方案 B"）
- 技术文章中穿插类比、比喻，让抽象概念变得直观

### 5. 专业性要求

- **准确性** — 技术名词、数据、引用必须准确，不编造不存在的 API 或工具
- **深度** — 不停留在表面介绍，要有原理分析、对比评测或实操细节
- **实用性** — 文章必须提供可落地的方法、代码或配置，读者能直接使用
- **结构清晰** — 使用二级/三级标题分层，关键信息用**加粗**标注，代码用代码块包裹
- **行文克制** — 不堆砌形容词，不过度渲染，用事实和逻辑说话

---

## Typical Workflow

### 首次使用

1. `npm install -g @wenyan-md/cli` — 安装 wenyan-cli
2. `pip install httpx` — 安装 Python 依赖
3. 配置环境变量（`WECHAT_APP_ID`、`WECHAT_APP_SECRET`）
4. `python3 wechat_publish.py check` — 验证环境
5. 配置 IP 白名单（本地模式 / Server 模式）
6. 写 Markdown → 预览 → 发布

### 日常使用

1. 编写 Markdown 文章（含 frontmatter）
2. `python3 wechat_publish.py publish article.md` — 发布到草稿箱
3. 登录公众号后台 → 草稿箱 → 发布
4. 在 [搜狗微信搜索](https://weixin.sogou.com/) 搜索文章标题，确认收录

### AI 辅助写作

1. 明确文章主题和目标读者，拟定行文思路与大纲
2. 让 AI 按照「文章写作规范」撰写 Markdown 内容（含 frontmatter + 配图）
3. 审查：检查是否有 AI 痕迹，配图是否充足且贴合内容
4. `python3 wechat_publish.py render article.md -o preview.html` — 预览排版效果
5. 按需让 AI 修改调整，润色语言，补充配图
6. `python3 wechat_publish.py publish article.md` — 发布到草稿箱
7. 公众号后台发布 → 搜狗微信搜索验证收录

---

## Troubleshooting

| 错误 | 原因 | 解决方案 |
|------|------|----------|
| `errcode: 40164` | IP 不在白名单 | `curl ifconfig.me` 获取 IP，添加到微信 API 白名单 |
| `errcode: 40001` | AppSecret 无效 | 在微信开发者平台重置 AppSecret |
| `wenyan: command not found` | wenyan-cli 未安装 | `npm install -g @wenyan-md/cli` |
| `httpx` ImportError | Python 依赖缺失 | `pip install httpx` |
| Server 连接超时 | 服务器未启动或端口不通 | 检查服务器防火墙，确认 7788 端口开放 |
| Token 缓存过期 | 正常现象，自动刷新 | 删除 `~/.wechat-publisher-token.json` 后重试 |
| 封面上传失败 | 图片格式不支持或文件损坏 | 使用 JPG/PNG 格式，确认文件可正常打开 |

---

## Notes

- 发布后文章进入**草稿箱**，需要登录公众号后台手动发布
- Access Token 自动缓存（有效期 2 小时），无需手动管理
- 支持数学公式（LaTeX）、代码高亮、链接自动转脚注等高级排版
- Server 模式下只需在服务器上配置 IP 白名单，本地 IP 可随意变动
- 文章发布到搜狗微信搜索被收录通常需要几小时到一天

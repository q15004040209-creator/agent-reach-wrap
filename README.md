# 🔍 Agent-Reach-Wrap

> AI Agent 的"眼睛" — 基于 [Agent-Reach](https://github.com/Panniantong/Agent-Reach) 的全网搜索封装，一套 CLI 覆盖 **Twitter / Reddit / YouTube / GitHub / B站 / 小红书**，零 API 费用。

##✨ 核心能力

-🌐 **全网搜索** — 语义搜索无需付费 Key（Exa MCP）
- 🐦 **Twitter/X** — 搜索推文、读内容、发推，纯 Cookie 认证
- 📺 **YouTube** — 字幕提取、视频摘要
- 📖 **Reddit** — 搜索帖子、读评论
- 📕 **小红书** — 搜索笔记、读详情、评论
- 🎵 **抖音** — 视频解析、无水印下载链接
- 💼 **LinkedIn** — 职位搜索、公司页面
- 📦 **GitHub** — 仓库搜索、Issue/PR
- 📡 **RSS** — 任意 RSS 源订阅

##🚀 快速开始

### 安装（一句话搞定）

```bash
pip install agent-reach
agent-reach install --env=auto
```

或让 AI Agent 自动安装：

```
帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/agent-reach/main/docs/install.md
```

### 自检（装完跑这个）

```bash
agent-reach doctor
```

## 📦 Python SDK

###1. 网页读取

```python
import subprocess

def read_webpage(url: str) -> str:
    """读取任意网页，返回 Markdown"""
    result = subprocess.run(
        ["curl", "-s", "-L", f"https://r.jina.ai/{url}"],
        capture_output=True, text=True
    )
    return result.stdout

content = read_webpage("https://example.com")
print(content)
```

### 2. YouTube 字幕提取

```python
import subprocess

def get_youtube_transcript(url: str) -> str:
    """提取 YouTube 视频字幕"""
    result = subprocess.run(
        ["yt-dlp", "--write-sub", "--skip-download", "--sub-lang", "zh-Hans,en", url],
        capture_output=True, text=True
    )
    return result.stdout

transcript = get_youtube_transcript("https://youtube.com/watch?v=xxxx")
print(transcript)
```

### 3. Twitter 搜索

```python
import subprocess

def twitter_search(query: str, limit: int = 10) -> str:
    """搜索 Twitter推文"""
    result = subprocess.run(
        ["twitter", "search", query, "--limit", str(limit)],
        capture_output=True, text=True
    )
    return result.stdout

tweets = twitter_search("AI Agent 2024", limit=5)
print(tweets)
```

### 4. GitHub 仓库搜索

```python
import subprocess

def github_search_repos(query: str, limit: int = 10) -> str:
    """搜索 GitHub 仓库"""
    result = subprocess.run(
        ["gh", "search", "repos", query, "--limit", str(limit), "--json", "name,url,stars"],
        capture_output=True, text=True
    )
    return result.stdout

repos = github_search_repos("LLM framework python")
print(repos)
```

### 5. 全网语义搜索（免 Key）

```python
import subprocess

def web_search(query: str, limit: int = 10) -> str:
    """全网语义搜索，无需 API Key"""
    result = subprocess.run(
        ["mcporter", "call", f"exa.search(query: '{query}', numResults: {limit})"],
        capture_output=True, text=True
    )
    return result.stdout

results = web_search("最好的 AI Agent 框架2024")
print(results)
```

### 6. Reddit 搜索

```python
import subprocess

def reddit_search(query: str, limit: int = 10) -> str:
    """搜索 Reddit 帖子"""
    result = subprocess.run(
        ["rdt", "search", query, "--limit", str(limit)],
        capture_output=True, text=True
    )
    return result.stdout

posts = reddit_search("Claude AI use cases")
print(posts)
```

### 7. 抖音视频解析

```python
import subprocess

def parse_douyin(share_link: str) -> dict:
    """解析抖音视频，获取无水印链接"""
    result = subprocess.run(
        ["mcporter", "call", f"douyin.parse_douyin_video_info(share_link: '{share_link}')"],
        capture_output=True, text=True
    )
    return result.stdout

info = parse_douyin("https://v.douyin.com/xxxxxx")
print(info)
```

### 8. 小红书搜索

```python
import subprocess

def xhs_search(query: str, limit: int = 10) -> str:
    """搜索小红书笔记"""
    result = subprocess.run(
        ["xhs", "search", query, "--limit", str(limit)],
        capture_output=True, text=True
    )
    return result.stdout

notes = xhs_search("AI 工具推荐")
print(notes)
```

## 🔧 完整配置指南

### Twitter 配置

```bash
pipx install twitter-cli
twitter login
```

### Reddit 配置

```bash
pipx install rdt-cli
rdt login
```

### 小红书配置

```bash
pipx install xiaohongshu-cli
xhs login
```

### GitHub CLI 配置

```bash
gh auth login
```

### 全网搜索（免 Key）

```bash
pipx install mcporter
mcporter server install exa
```

##🏗️ 架构

```
AI Agent
  ↓（调用 agent-reach-wrap SDK）
┌─────────────────────────────────────────────┐
│           Agent-Reach 工具层                │
│  twitter-cli │ rdt-cli │ yt-dlp │ gh CLI   │
└─────────────────────────────────────────────┘
  ↓（每个平台独立上游工具）
🌐 Twitter / Reddit / YouTube / GitHub / B站 / 小红书 / 抖音 / LinkedIn / RSS
```

## 📊 平台覆盖

| 平台 | 读取 | 搜索 | 发帖/评论 | 需认证 |
|------|------|------|-----------|--------|
| 网页 | ✅ | — | — | ❌ |
| YouTube | ✅ | ✅ | — | ❌ |
| Twitter/X | ✅ | ✅ | ✅ | Cookie |
| Reddit | ✅ | ✅ | — | Cookie |
| GitHub | ✅ | ✅ | ✅ | Token |
| B站 | ✅ | ✅ | — | ❌ |
| 小红书 | ✅ | ✅ | ✅ | Cookie |
| 抖音 | ✅ | ✅ | — | ❌ |
| LinkedIn | ✅ | ✅ | — | Cookie |
| 微信公众号 | ✅ | ✅ | — | ❌ |
| 微博 | ✅ | ✅ | — | ❌ |
| RSS | ✅ | ✅ | — | ❌ |

## ⚠️ 安全建议

- Cookie 仅存储本地 `~/.agent-reach/config.yaml`，不上传
- **建议使用小号**，不要用主账号
- 生产环境使用 `agent-reach install --safe`

## 📄 许可证

MIT — 商用友好。

## 🔗 链接

- 原始项目：https://github.com/Panniantong/Agent-Reach
- 官方文档：https://github.com/Panniantong/Agent-Reach#readme
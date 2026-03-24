# Twitter 信息流爬虫 Skill

一个 Claude Code Skill。告诉 Claude「帮我采集 Twitter 信息流」或「把这个博主的推文全扒下来」，它就会自己连接你的 Chrome、拦截 API、翻页采集、去重、输出统计。

你不需要写一行代码。

## 什么是 Skill

Skill 是 Claude Code 的能力扩展包。一个 `.md` 文件定义了 Claude 在特定场景下应该怎么做——读什么文件、调什么工具、按什么流程执行。

把 Skill 放进 `.claude/skills/` 目录，Claude 就学会了一项新技能。

这个 Skill 教会 Claude 采集 Twitter 数据。

## 设计哲学

**给目的和约束，不给步骤。** Skill 不是脚本——它告诉 Claude「你要达成什么」和「你不能做什么」，具体怎么做由模型自己决定。

**自包含。** 脚本、数据、文档全在一个目录里。拿走就能用，不依赖外部。

**工具跟着 Skill 长。** 使用过程中写的新工具自动归入 `scripts/`，下次调用时 Claude 会先检查已有工具，不重复造轮子。

## 能做什么

**采集 For You 信息流** — 拦截 HomeTimeline GraphQL 响应，用 fetch + cursor 翻页。推荐池耗尽自动刷新页面继续采。

**采集任意博主全量推文** — 导航到博主页面，拦截 UserTweets 请求，支持批量。每人最多约 3200 条（Twitter API 上限）。

**采集字段** — 推文文本、用户名、@handle、粉丝数、点赞、转发、回复、浏览量、书签、引用、创建时间、语言、媒体URL、hashtags、是否转推/引用。

## 前置条件

- Python 3.8+（`websockets` 库）
- Chrome 开启远程调试：

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/Chrome-Profiles/twitter" &
```

在这个 Chrome 里登录 Twitter。

## 安装

把整个目录放到你的 Claude Code 项目的 `.claude/skills/` 下：

```
.claude/skills/twitter-scraper/
├── SKILL.md          # Skill 定义
├── scripts/
│   ├── scraper.py    # 信息流采集
│   └── user_scraper.py  # 博主采集
└── output/           # 自动生成
```

## 使用

在 Claude Code 里直接说：

- 「帮我采 500 条 Twitter 信息流」
- 「把 @elonmusk 的推文全扒下来」
- 「批量采集这几个博主：@user1 @user2 @user3」

或者直接跑脚本：

```bash
# 信息流
python3 scripts/scraper.py -n 500

# 单个博主
python3 scripts/user_scraper.py @elonmusk

# 批量博主
python3 scripts/user_scraper.py @user1 @user2 @user3
```

## 技术原理

通过 CDP（Chrome DevTools Protocol）WebSocket 连接已登录的 Chrome。在页面上下文里用 `fetch()` 调用 Twitter 的 GraphQL API，携带真实 session cookies。请求模式和正常刷信息流一模一样——Twitter 后端无法区分。

不导出 cookies，不硬编码 token（Bearer token 是 Twitter Web App 的公开固定值），认证来自你登录的 Chrome session。

## 风控

信息流：每 15 分钟约 150 次请求上限。3 秒间隔可采约 1500 条。

博主：更宽松。一次 session 采 5 个博主 × 3200 条没问题。

## License

MIT

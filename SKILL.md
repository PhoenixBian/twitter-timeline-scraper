---
name: twitter-scraper
description: |
  Twitter 信息流和博主推文采集。通过 CDP 连接已登录的 Chrome，
  拦截 GraphQL API，自动翻页采集。支持 For You / Following 信息流和任意博主全量推文。
  当用户说"采集推特"、"扒推文"、"Twitter爬虫"时使用。
---

# Twitter 采集 Skill

通过 CDP 连接 Chrome，采集 Twitter 信息流或博主推文。

参数：$ARGUMENTS

---

## 前置条件

Chrome 调试实例运行中（端口 9222），已登录 Twitter。

如果 Chrome 未运行：
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/Chrome-Profiles/twitter" &
```

## 两种模式

### 信息流采集

```bash
# For You（默认）
python3 scripts/scraper.py -n 500

# Following
python3 scripts/scraper.py -n 500 --following

# 不限量（推荐池耗尽自动停止）
python3 scripts/scraper.py -n 99999
```

### 博主采集

```bash
# 单个博主
python3 scripts/user_scraper.py @elonmusk

# 批量
python3 scripts/user_scraper.py @user1 @user2 @user3

# 限制条数
python3 scripts/user_scraper.py @elonmusk -n 100
```

## 输出

结果保存在 `output/`，同时输出 `.jsonl`（实时）和 `.json`（最终）。

采集完自动打印统计：总数、平均互动、语言分布、Top 10 高赞。

## 边界

- 信息流每 15 分钟约 150 次请求上限，3 秒间隔安全
- 博主每人最多约 3200 条（Twitter API 限制）
- 需要 `websockets` 库

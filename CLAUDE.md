# 多平台文章同步助手

## 项目简介

本地桌面工具，将同一篇 Markdown 文章一键同步发布到 6 个内容平台的草稿箱，用户手动确认后发布。

## 技术栈

- 后端：Python 3.10+ / FastAPI / Playwright / SQLite
- 前端：单页面 HTML + 原生 CSS + 原生 JS（marked.js CDN）
- 虚拟环境：`sync-venv/`，命令用 `sync-venv/Scripts/python` 或 `sync-venv/Scripts/pip`

## 当前进度

**Task 1 已完成**：虚拟环境已创建、依赖已安装、Playwright Chromium 已下载、目录结构已搭建、Git 已初始化并推送到 `https://github.com/xuesentang/sync-message`。

**剩余 Task 2-17**，详见 `docs/superpowers/plans/2026-05-12-multi-platform-sync.md`。

**产品需求文档**：`C:\Users\28707\.claude\plans\firecraw-mcp-sprightly-toucan.md`（本文件中未重复的内容以该文档为准）。

## 关键约束

### 1. CSS 选择器必须验证（最重要）
计划文件中所有 Playwright 选择器（如 `input[placeholder*="标题"]`、`.editor-content textarea` 等）都是推测的模板，从未在真实网站上测试过。**编写每个平台的适配器前，必须先用 Playwright 打开该平台的编辑器页面，用浏览器开发者工具确认正确的 CSS 选择器。** 直接复制计划中的选择器大概率不工作。

### 2. 不要改架构
- 适配器模式（一个平台一个 adapter）已确定，不要改成其他模式
- 6 个平台（掘金/CSDN/知乎/百家号/公众号/今日头条）已确定，不要增减
- B站和小红书已明确排除，不要尝试加入

### 3. 用户能力约束
- 用户只会 Python，不懂前端（HTML/CSS/JS）和数据库（SQLite）
- 前端代码要一次性写对，用户不会自己调试前端问题
- 后端代码保持简单直白，不要用高级 Python 特性

### 4. 沟通
- 默认用中文
- 遇到计划未覆盖的决策点，先问用户再动手
- 不要建议引入新框架或重构

## 设计决策（为什么这么做）

| 决策 | 原因 |
|------|------|
| 存草稿箱而非直接发布 | 各平台反爬检测，草稿箱更安全 |
| 掘金用 MD，其余用 HTML | 掘金只支持 Markdown；其他平台接受 HTML |
| 图片不自动上传 CDN | 实现复杂，用户一天一篇手工补图可接受 |
| 百家号用 REST API | 唯一有官方 API 的平台 |
| 其余 5 平台用 Playwright | 都没有官方 API，只能模拟浏览器 |
| 浏览器可见（非 headless） | headless 更容易被识别为机器人 |
| `.env` 存凭据 | 不提交到 Git，安全且简单 |
| 发布结果独立，不互相回滚 | 一个平台失败不影响其他 |
| 排除小红书 | 需要逆向签名算法，封号风险高 |
| 排除 B站专栏 | 频率限制严格，社区验证不稳定 |

## 目录结构

```
多平台文章同步助手/
├── main.py              # FastAPI 入口
├── config.py
├── models.py
├── db.py                # SQLite 发布历史
├── converter.py         # Markdown → HTML
├── orchestrator.py      # 多平台编排
├── adapters/            # 各平台适配器
│   ├── base.py
│   ├── baijiahao.py     # REST API
│   ├── juejin.py        # Playwright
│   ├── csdn.py          # Playwright
│   ├── zhihu.py         # Playwright
│   ├── wechat_mp.py     # Playwright
│   └── toutiao.py       # Playwright
├── templates/index.html
├── static/style.css
├── static/app.js
├── browser/profile/     # Playwright 持久化数据
├── data/history.db      # SQLite 数据库
├── .env / .env.example
└── docs/superpowers/plans/2026-05-12-multi-platform-sync.md
```

## 启动方式

```bash
cd "D:\多平台文章同步助手"
sync-venv/Scripts/python main.py
```

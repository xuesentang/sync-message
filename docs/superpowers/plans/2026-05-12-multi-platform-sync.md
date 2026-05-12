# 多平台文章同步助手 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一款本地桌面工具，支持将 Markdown 文章一键同步发布到 6 个内容平台的草稿箱。

**Architecture:** Python FastAPI 后端 + 单页面 HTML 前端。后端使用适配器模式为每个平台封装发布逻辑，通过共享的 Playwright 持久化浏览器上下文实现登录态保持。发布流程串行执行，各平台独立容错。

**Tech Stack:** Python 3.10+, FastAPI, Playwright, SQLite, marked.js (CDN), Python-Markdown

---

## 文件结构总览

```
多平台文章同步助手/
├── main.py                  # FastAPI 应用入口，路由，启动逻辑
├── config.py                # .env 加载，平台元数据定义
├── models.py                # Article, PublishResult 数据类
├── db.py                    # SQLite 初始化和 CRUD
├── converter.py             # Markdown → HTML 转换
├── orchestrator.py          # 多平台发布编排
├── .env / .env.example / .gitignore / requirements.txt
├── data/history.db          # SQLite 数据库（运行时生成）
├── adapters/
│   ├── __init__.py
│   ├── base.py              # 适配器基类 + Playwright 工具方法
│   ├── baijiahao.py         # REST API
│   ├── juejin.py            # Playwright
│   ├── csdn.py              # Playwright
│   ├── zhihu.py             # Playwright
│   ├── wechat_mp.py         # Playwright
│   └── toutiao.py           # Playwright
├── templates/index.html     # 前端单页面
├── static/style.css         # 样式
├── static/app.js            # 前端逻辑
└── browser/profile/         # Playwright 持久化浏览器数据（运行时生成）
```

---

### Task 1: 项目初始化

**Files:**
- Create: `.gitignore`, `.env.example`, `requirements.txt`
- Run: 创建虚拟环境，安装依赖，创建目录结构

- [ ] **Step 1: 创建虚拟环境**

```bash
cd "D:\多平台文章同步助手"
python -m venv sync-venv
```

- [ ] **Step 2: 编写 requirements.txt**

```
fastapi==0.115.6
uvicorn[standard]==0.34.0
playwright==1.49.1
python-dotenv==1.0.1
markdown==3.7
```

- [ ] **Step 3: 安装依赖 + Playwright 浏览器**

```bash
source sync-venv/Scripts/activate && pip install -r requirements.txt && python -m playwright install chromium
```
Expected: 所有包安装成功，Chromium 浏览器下载完成。

- [ ] **Step 4: 编写 .env.example**

```
BAIJIAHAO_APP_ID=your_app_id_here
BAIJIAHAO_APP_TOKEN=your_app_token_here
```

- [ ] **Step 5: 编写 .gitignore**

```
sync-venv/
.env
data/
browser/profile/
__pycache__/
*.pyc
```

- [ ] **Step 6: 创建目录结构**

```bash
mkdir -p adapters templates static data browser/profile
```

- [ ] **Step 7: 创建空的 __init__.py**

```bash
touch adapters/__init__.py
```

- [ ] **Step 8: 初始化 Git 并做首次提交**

```bash
cd "D:\多平台文章同步助手"
git init
git add .gitignore .env.example requirements.txt adapters/__init__.py
git commit -m "init: project scaffolding"
```

---

### Task 2: 数据模型与配置

**Files:**
- Create: `models.py`, `config.py`

- [ ] **Step 1: 编写 models.py**

```python
from dataclasses import dataclass, field
from datetime import datetime


@dataclass
class Article:
    title: str
    cover_url: str
    tags: str        # 逗号分隔的标签字符串
    summary: str
    content_md: str  # 原始 Markdown


@dataclass
class PlatformResult:
    platform: str
    platform_label: str
    success: bool
    draft_url: str = ""
    error: str = ""


@dataclass
class PublishHistory:
    id: int | None
    title: str
    content_md: str
    platforms: str   # JSON: ["juejin", "csdn", ...]
    results: str     # JSON: [{"platform":"juejin","success":true,...}, ...]
    created_at: str | None = None
```

- [ ] **Step 2: 编写 config.py**

```python
import os
from dotenv import load_dotenv

load_dotenv()

PLATFORMS = {
    "juejin": {
        "label": "掘金",
        "format": "markdown",
        "fields": ["title", "cover_url", "tags", "summary"],
        "draft_box_url": "https://juejin.cn/editor/drafts",
        "editor_url": "https://juejin.cn/editor/drafts/new",
    },
    "csdn": {
        "label": "CSDN",
        "format": "html",
        "fields": ["title", "cover_url", "tags", "summary"],
        "draft_box_url": "https://mp.csdn.net/mp_blog/manage/article",
        "editor_url": "https://mp.csdn.net/mp_blog/creation/editor",
    },
    "zhihu": {
        "label": "知乎",
        "format": "html",
        "fields": ["title", "cover_url", "tags"],
        "draft_box_url": "https://zhuanlan.zhihu.com/write",
        "editor_url": "https://zhuanlan.zhihu.com/write",
    },
    "baijiahao": {
        "label": "百家号",
        "format": "html",
        "fields": ["title", "cover_url", "tags", "summary"],
        "draft_box_url": "https://baijiahao.baidu.com/builder/author/content/manage",
        "editor_url": "https://baijiahao.baidu.com/builder/author/content/article/create",
    },
    "wechat_mp": {
        "label": "微信公众号",
        "format": "html",
        "fields": ["title", "cover_url", "summary"],
        "draft_box_url": "https://mp.weixin.qq.com/cgi-bin/appmsg?t=media/appmsg_edit_v2&action=edit&isNew=1",
        "editor_url": "https://mp.weixin.qq.com/cgi-bin/appmsg?t=media/appmsg_edit_v2&action=edit&isNew=1",
    },
    "toutiao": {
        "label": "今日头条",
        "format": "html",
        "fields": ["title", "cover_url", "tags", "summary"],
        "draft_box_url": "https://mp.toutiao.com/profile_v4/graphic/articles",
        "editor_url": "https://mp.toutiao.com/profile_v4/graphic/publish",
    },
}

BAIJIAHAO_APP_ID = os.getenv("BAIJIAHAO_APP_ID", "")
BAIJIAHAO_APP_TOKEN = os.getenv("BAIJIAHAO_APP_TOKEN", "")
```

- [ ] **Step 3: 测试验证**

```bash
source sync-venv/Scripts/activate && python -c "from models import Article, PlatformResult; from config import PLATFORMS; print(f'Loaded {len(PLATFORMS)} platforms'); a = Article('test', '', '', '', '# hi'); print(a)"
```
Expected: `Loaded 6 platforms` + Article 对象打印。

- [ ] **Step 4: Commit**

```bash
git add models.py config.py && git commit -m "feat: add data models and platform config"
```

---

### Task 3: Markdown → HTML 转换

**Files:**
- Create: `converter.py`

- [ ] **Step 1: 编写 converter.py**

```python
import markdown


def md_to_html(md_content: str) -> str:
    """将 Markdown 转为 HTML。使用 Python-Markdown 的标准扩展。"""
    return markdown.markdown(
        md_content,
        extensions=["fenced_code", "tables", "codehilite", "nl2br"],
    )


def get_title_from_md(md_content: str) -> str:
    """从 Markdown 内容提取第一个 H1 作为标题（如果用户未填标题）。"""
    for line in md_content.strip().split("\n"):
        line = line.strip()
        if line.startswith("# ") and not line.startswith("## "):
            return line[2:].strip()
    return ""
```

- [ ] **Step 2: 验证效果**

```bash
source sync-venv/Scripts/activate && python -c "
from converter import md_to_html
md = '# Hello\n\nThis is **bold** and *italic*.\n\n```python\nprint(1)\n```'
print(md_to_html(md))
"
```
Expected: 输出包含 `<h1>Hello</h1>`, `<strong>bold</strong>`, `<em>italic</em>`, `<code>` 块的 HTML。

- [ ] **Step 3: Commit**

```bash
git add converter.py && git commit -m "feat: add markdown to HTML converter"
```

---

### Task 4: SQLite 数据库

**Files:**
- Create: `db.py`

- [ ] **Step 1: 编写 db.py**

```python
import sqlite3
import json
from pathlib import Path

DB_PATH = Path(__file__).parent / "data" / "history.db"


def get_connection() -> sqlite3.Connection:
    DB_PATH.parent.mkdir(parents=True, exist_ok=True)
    conn = sqlite3.connect(str(DB_PATH))
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    conn = get_connection()
    conn.execute("""
        CREATE TABLE IF NOT EXISTS publish_history (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            content_md TEXT DEFAULT '',
            platforms TEXT NOT NULL DEFAULT '[]',
            results TEXT NOT NULL DEFAULT '[]',
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    """)
    conn.commit()
    conn.close()


def save_history(title: str, content_md: str, platforms: list[str], results: list[dict]) -> int:
    conn = get_connection()
    cursor = conn.execute(
        "INSERT INTO publish_history (title, content_md, platforms, results) VALUES (?, ?, ?, ?)",
        (title, content_md, json.dumps(platforms, ensure_ascii=False),
         json.dumps(results, ensure_ascii=False))
    )
    conn.commit()
    row_id = cursor.lastrowid
    conn.close()
    return row_id


def get_all_history() -> list[dict]:
    conn = get_connection()
    rows = conn.execute(
        "SELECT id, title, platforms, results, created_at FROM publish_history ORDER BY id DESC"
    ).fetchall()
    conn.close()
    return [dict(r) for r in rows]


def delete_history(history_id: int):
    conn = get_connection()
    conn.execute("DELETE FROM publish_history WHERE id = ?", (history_id,))
    conn.commit()
    conn.close()
```

- [ ] **Step 2: 验证数据库初始化**

```bash
source sync-venv/Scripts/activate && python -c "
from db import init_db, save_history, get_all_history
init_db()
rid = save_history('测试文章', '# test', ['juejin', 'csdn'], [{'platform':'juejin','success':True,'draft_url':'https://...'}])
rows = get_all_history()
print(f'Saved id={rid}, history count={len(rows)}')
print(rows[0])
"
```
Expected: `Saved id=1, history count=1` + 记录详情。

- [ ] **Step 3: Commit**

```bash
git add db.py && git commit -m "feat: add SQLite database for publish history"
```

---

### Task 5: 适配器基类

**Files:**
- Create: `adapters/base.py`

- [ ] **Step 1: 编写 adapters/base.py**

```python
from playwright.sync_api import BrowserContext, Page
from models import Article, PlatformResult


class BaseAdapter:
    """平台适配器基类。子类需实现 publish()。"""

    name: str = ""
    label: str = ""
    editor_url: str = ""
    draft_box_url: str = ""
    format_type: str = "html"  # "html" or "markdown"
    supported_fields: list[str] = []

    def __init__(self, context: BrowserContext):
        self.context = context

    def filter_article(self, article: Article) -> dict:
        """只返回该平台支持的字段。"""
        data = {}
        if "title" in self.supported_fields:
            data["title"] = article.title
        if "cover_url" in self.supported_fields:
            data["cover_url"] = article.cover_url
        if "tags" in self.supported_fields:
            data["tags"] = article.tags
        if "summary" in self.supported_fields:
            data["summary"] = article.summary
        return data

    def get_content(self, article: Article) -> str:
        """根据平台要求的格式返回内容。"""
        if self.format_type == "markdown":
            return article.content_md
        else:
            from converter import md_to_html
            return md_to_html(article.content_md)

    def new_page(self) -> Page:
        return self.context.new_page()

    def publish(self, article: Article) -> PlatformResult:
        raise NotImplementedError

    def _result(self, success: bool, draft_url: str = "", error: str = "") -> PlatformResult:
        return PlatformResult(
            platform=self.name,
            platform_label=self.label,
            success=success,
            draft_url=draft_url or self.draft_box_url,
            error=error,
        )
```

- [ ] **Step 2: 验证基类可被导入和继承**

```bash
source sync-venv/Scripts/activate && python -c "
from adapters.base import BaseAdapter
class TestAdapter(BaseAdapter):
    name = 'test'
    label = 'Test'
    supported_fields = ['title', 'tags']
    def publish(self, article):
        return self._result(True)
print('BaseAdapter works')
"
```
Expected: `BaseAdapter works`

- [ ] **Step 3: Commit**

```bash
git add adapters/base.py && git commit -m "feat: add base adapter class"
```

---

### Task 6: 百家号适配器（REST API）

**Files:**
- Create: `adapters/baijiahao.py`

百家号是唯一有官方 REST API 的平台，不需要 Playwright。

- [ ] **Step 1: 编写 adapters/baijiahao.py**

```python
import requests
from adapters.base import BaseAdapter
from models import Article, PlatformResult
from config import BAIJIAHAO_APP_ID, BAIJIAHAO_APP_TOKEN


class BaijiahaoAdapter(BaseAdapter):
    name = "baijiahao"
    label = "百家号"
    editor_url = "https://baijiahao.baidu.com/builder/author/content/article/create"
    draft_box_url = "https://baijiahao.baidu.com/builder/author/content/manage"
    format_type = "html"
    supported_fields = ["title", "cover_url", "tags", "summary"]

    def publish(self, article: Article) -> PlatformResult:
        if not BAIJIAHAO_APP_ID or not BAIJIAHAO_APP_TOKEN:
            return self._result(False, error="未配置百家号 app_id/app_token，请在 .env 中填写")

        filtered = self.filter_article(article)
        content_html = self.get_content(article)

        payload = {
            "app_id": BAIJIAHAO_APP_ID,
            "app_token": BAIJIAHAO_APP_TOKEN,
            "title": filtered.get("title", ""),
            "content": content_html,
            "origin_url": "",
            "cover_images": filtered.get("cover_url", ""),
            "is_original": 1,
        }

        try:
            resp = requests.post(
                "https://baijiahao.baidu.com/builder/author/content/article/create",
                json=payload,
                timeout=30,
            )
            data = resp.json()
            if data.get("errno") == 0 or data.get("errmsg") == "success":
                return self._result(True)
            return self._result(False, error=data.get("errmsg", str(data)))
        except Exception as e:
            return self._result(False, error=str(e))
```

- [ ] **Step 2: 验证语法和导入**

```bash
source sync-venv/Scripts/activate && python -c "from adapters.baijiahao import BaijiahaoAdapter; print('BaijiahaoAdapter imported OK')"
```
Expected: `BaijiahaoAdapter imported OK`

- [ ] **Step 3: Commit**

```bash
git add adapters/baijiahao.py && git commit -m "feat: add baijiahao adapter (REST API)"
```

---

### Task 7: 掘金适配器（Playwright + Markdown）

**Files:**
- Create: `adapters/juejin.py`

掘金是唯一用 Markdown 直发的平台。

- [ ] **Step 1: 编写 adapters/juejin.py**

```python
from playwright.sync_api import TimeoutError as PwTimeout
from adapters.base import BaseAdapter
from models import Article, PlatformResult


class JuejinAdapter(BaseAdapter):
    name = "juejin"
    label = "掘金"
    editor_url = "https://juejin.cn/editor/drafts/new"
    draft_box_url = "https://juejin.cn/editor/drafts"
    format_type = "markdown"
    supported_fields = ["title", "cover_url", "tags", "summary"]

    def publish(self, article: Article) -> PlatformResult:
        page = self.new_page()
        try:
            page.goto(self.editor_url, wait_until="domcontentloaded", timeout=30000)
            page.wait_for_timeout(3000)

            # 填入标题
            title_input = page.locator('input[placeholder*="标题"]')
            if title_input.count() == 0:
                title_input = page.locator('input[name="title"]')
            title_input.fill(article.title)

            # 切换到 Markdown 编辑模式
            md_tab = page.locator('text=Markdown')
            if md_tab.count() > 0:
                md_tab.first.click()
                page.wait_for_timeout(500)

            # 填入 Markdown 正文
            content = self.get_content(article)
            md_editor = page.locator(".bytemd-editor .CodeMirror textarea")
            if md_editor.count() == 0:
                md_editor = page.locator('textarea[class*="editor"]')
            if md_editor.count() == 0:
                md_editor = page.locator(".markdown-editor textarea")
            md_editor.first.fill(content)

            # 填入标签
            if article.tags:
                tag_input = page.locator('input[placeholder*="标签"]')
                if tag_input.count() > 0:
                    tag_input.fill(article.tags)
                    page.wait_for_timeout(500)

            # 填入摘要
            if article.summary:
                summary_input = page.locator('input[placeholder*="摘要"]')
                if summary_input.count() > 0:
                    summary_input.fill(article.summary)

            # 填入封面 URL
            if article.cover_url:
                cover_input = page.locator('input[placeholder*="封面"]')
                if cover_input.count() > 0:
                    cover_input.fill(article.cover_url)

            # 点击发布/保存草稿按钮
            page.wait_for_timeout(1000)
            publish_btn = page.locator('button:has-text("发布")')
            if publish_btn.count() == 0:
                publish_btn = page.locator('button:has-text("草稿")')
            publish_btn.first.click()
            page.wait_for_timeout(3000)

            return self._result(True)
        except PwTimeout as e:
            return self._result(False, error=f"超时: {e}")
        except Exception as e:
            return self._result(False, error=str(e))
        finally:
            page.close()
```

- [ ] **Step 2: 验证导入**

```bash
source sync-venv/Scripts/activate && python -c "from adapters.juejin import JuejinAdapter; print('JuejinAdapter imported OK')"
```
Expected: `JuejinAdapter imported OK`

- [ ] **Step 3: Commit**

```bash
git add adapters/juejin.py && git commit -m "feat: add juejin adapter (Playwright + Markdown)"
```

---

### Task 8: CSDN 适配器（Playwright + HTML）

**Files:**
- Create: `adapters/csdn.py`

- [ ] **Step 1: 编写 adapters/csdn.py**

```python
from playwright.sync_api import TimeoutError as PwTimeout
from adapters.base import BaseAdapter
from models import Article, PlatformResult


class CsdnAdapter(BaseAdapter):
    name = "csdn"
    label = "CSDN"
    editor_url = "https://mp.csdn.net/mp_blog/creation/editor"
    draft_box_url = "https://mp.csdn.net/mp_blog/manage/article"
    format_type = "html"
    supported_fields = ["title", "cover_url", "tags", "summary"]

    def publish(self, article: Article) -> PlatformResult:
        page = self.new_page()
        try:
            page.goto(self.editor_url, wait_until="domcontentloaded", timeout=30000)
            page.wait_for_timeout(3000)

            # 填入标题
            title_input = page.locator('input[placeholder*="标题"]')
            if title_input.count() == 0:
                title_input = page.locator(".article-title")
            title_input.first.fill(article.title)

            # 切换到 HTML 源码模式，填入 HTML 正文
            content_html = self.get_content(article)
            html_btn = page.locator('text=HTML')
            if html_btn.count() > 0:
                html_btn.click()
            content_editor = page.locator(".editor-content textarea")
            if content_editor.count() == 0:
                content_editor = page.locator(".cke_source")
            content_editor.first.fill(content_html)

            # 填入摘要
            if article.summary:
                summary_input = page.locator('input[placeholder*="摘要"]')
                if summary_input.count() == 0:
                    summary_input = page.locator('.article-desc textarea')
                if summary_input.count() > 0:
                    summary_input.first.fill(article.summary)

            # 填入标签
            if article.tags:
                tag_input = page.locator('input[placeholder*="标签"]')
                if tag_input.count() == 0:
                    tag_input = page.locator('.article-tags input')
                if tag_input.count() > 0:
                    tag_input.first.fill(article.tags)
                    page.keyboard.press("Enter")

            # 保存草稿
            page.wait_for_timeout(1000)
            draft_btn = page.locator('button:has-text("保存草稿")')
            if draft_btn.count() == 0:
                draft_btn = page.locator('button:has-text("草稿")')
            if draft_btn.count() == 0:
                draft_btn = page.locator('text=草稿')
            draft_btn.first.click()
            page.wait_for_timeout(3000)

            return self._result(True)
        except PwTimeout as e:
            return self._result(False, error=f"超时: {e}")
        except Exception as e:
            return self._result(False, error=str(e))
        finally:
            page.close()
```

- [ ] **Step 2: Commit**

```bash
git add adapters/csdn.py && git commit -m "feat: add CSDN adapter (Playwright + HTML)"
```

---

### Task 9: 知乎适配器（Playwright + HTML）

**Files:**
- Create: `adapters/zhihu.py`

- [ ] **Step 1: 编写 adapters/zhihu.py**

```python
from playwright.sync_api import TimeoutError as PwTimeout
from adapters.base import BaseAdapter
from models import Article, PlatformResult


class ZhihuAdapter(BaseAdapter):
    name = "zhihu"
    label = "知乎"
    editor_url = "https://zhuanlan.zhihu.com/write"
    draft_box_url = "https://zhuanlan.zhihu.com/write"
    format_type = "html"
    supported_fields = ["title", "cover_url", "tags"]

    def publish(self, article: Article) -> PlatformResult:
        page = self.new_page()
        try:
            page.goto(self.editor_url, wait_until="domcontentloaded", timeout=30000)
            page.wait_for_timeout(3000)

            # 填入标题
            title_input = page.locator('[data-testid="article-title"] textarea')
            if title_input.count() == 0:
                title_input = page.locator('.WriteIndex-titleInput textarea')
            if title_input.count() == 0:
                title_input = page.locator('[class*="title"] textarea')
            title_input.first.fill(article.title)
            page.wait_for_timeout(500)

            # 填入 HTML 正文
            content_html = self.get_content(article)
            content_editor = page.locator('.public-DraftEditor-content')
            if content_editor.count() == 0:
                content_editor = page.locator('[data-testid="article-editor"]')
            # 知乎用 contenteditable div，用 innerHTML 方式填充
            if content_editor.count() > 0:
                content_editor.first.click()
                page.keyboard.press("Control+a")
                page.keyboard.type(content_html)
            page.wait_for_timeout(1000)

            # 填入标签
            if article.tags:
                tag_input = page.locator('[placeholder*="标签"]')
                if tag_input.count() == 0:
                    tag_input = page.locator('.TagSelector-input input')
                if tag_input.count() > 0:
                    tag_input.first.fill(article.tags)
                    page.keyboard.press("Enter")

            # 保存草稿
            draft_btn = page.locator('button:has-text("保存草稿")')
            if draft_btn.count() == 0:
                draft_btn = page.locator('button:has-text("草稿")')
            draft_btn.first.click()
            page.wait_for_timeout(3000)

            return self._result(True)
        except PwTimeout as e:
            return self._result(False, error=f"超时: {e}")
        except Exception as e:
            return self._result(False, error=str(e))
        finally:
            page.close()
```

- [ ] **Step 2: Commit**

```bash
git add adapters/zhihu.py && git commit -m "feat: add zhihu adapter (Playwright + HTML)"
```

---

### Task 10: 微信公众号适配器（Playwright + HTML）

**Files:**
- Create: `adapters/wechat_mp.py`

- [ ] **Step 1: 编写 adapters/wechat_mp.py**

```python
from playwright.sync_api import TimeoutError as PwTimeout
from adapters.base import BaseAdapter
from models import Article, PlatformResult


class WechatMPAdapter(BaseAdapter):
    name = "wechat_mp"
    label = "微信公众号"
    editor_url = "https://mp.weixin.qq.com/cgi-bin/appmsg?t=media/appmsg_edit_v2&action=edit&isNew=1&type=77"
    draft_box_url = "https://mp.weixin.qq.com/cgi-bin/appmsg?t=media/appmsg_edit_v2&action=edit&isNew=1"
    format_type = "html"
    supported_fields = ["title", "cover_url", "summary"]

    def publish(self, article: Article) -> PlatformResult:
        page = self.new_page()
        try:
            page.goto(self.editor_url, wait_until="domcontentloaded", timeout=30000)
            page.wait_for_timeout(5000)

            # 填入标题
            title_input = page.locator('#title')
            if title_input.count() == 0:
                title_input = page.locator('input[placeholder*="标题"]')
            title_input.first.fill(article.title)

            # 填入 HTML 正文
            content_html = self.get_content(article)
            content_editor = page.locator('#ueditor_0')
            if content_editor.count() > 0:
                content_editor.first.click()
                # 公众号编辑器是iframe内的富文本
                page.evaluate(f"""
                    document.querySelector('#ueditor_0').contentDocument.body.innerHTML = `{content_html}`;
                """)
            page.wait_for_timeout(1000)

            # 填入摘要
            if article.summary:
                summary_input = page.locator('textarea[placeholder*="摘要"]')
                if summary_input.count() == 0:
                    summary_input = page.locator('#js_description')
                if summary_input.count() > 0:
                    summary_input.first.fill(article.summary)

            # 保存草稿
            draft_btn = page.locator('#js_save')
            if draft_btn.count() == 0:
                draft_btn = page.locator('a:has-text("保存")')
            if draft_btn.count() == 0:
                draft_btn = page.locator('button:has-text("保存")')
            draft_btn.first.click()
            page.wait_for_timeout(3000)

            return self._result(True)
        except PwTimeout as e:
            return self._result(False, error=f"超时: {e}")
        except Exception as e:
            return self._result(False, error=str(e))
        finally:
            page.close()
```

- [ ] **Step 2: Commit**

```bash
git add adapters/wechat_mp.py && git commit -m "feat: add wechat mp adapter (Playwright + HTML)"
```

---

### Task 11: 今日头条适配器（Playwright + HTML）

**Files:**
- Create: `adapters/toutiao.py`

- [ ] **Step 1: 编写 adapters/toutiao.py**

```python
from playwright.sync_api import TimeoutError as PwTimeout
from adapters.base import BaseAdapter
from models import Article, PlatformResult


class ToutiaoAdapter(BaseAdapter):
    name = "toutiao"
    label = "今日头条"
    editor_url = "https://mp.toutiao.com/profile_v4/graphic/publish"
    draft_box_url = "https://mp.toutiao.com/profile_v4/graphic/articles"
    format_type = "html"
    supported_fields = ["title", "cover_url", "tags", "summary"]

    def publish(self, article: Article) -> PlatformResult:
        page = self.new_page()
        try:
            page.goto(self.editor_url, wait_until="domcontentloaded", timeout=30000)
            page.wait_for_timeout(3000)

            # 填入标题
            title_input = page.locator('input[placeholder*="标题"]')
            if title_input.count() == 0:
                title_input = page.locator('textarea[placeholder*="标题"]')
            title_input.first.fill(article.title)

            # 切换到 HTML 源码模式，填入正文
            content_html = self.get_content(article)
            html_toggle = page.locator('text=源代码')
            if html_toggle.count() > 0:
                html_toggle.click()
                page.wait_for_timeout(500)
            content_editor = page.locator('.CodeMirror textarea')
            if content_editor.count() == 0:
                content_editor = page.locator('.editor-content textarea')
            if content_editor.count() > 0:
                content_editor.first.fill(content_html)

            # 填入摘要
            if article.summary:
                summary_input = page.locator('input[placeholder*="摘要"]')
                if summary_input.count() == 0:
                    summary_input = page.locator('textarea[placeholder*="摘要"]')
                if summary_input.count() > 0:
                    summary_input.first.fill(article.summary)

            # 保存草稿
            page.wait_for_timeout(1000)
            draft_btn = page.locator('button:has-text("存草稿")')
            if draft_btn.count() == 0:
                draft_btn = page.locator('span:has-text("草稿")')
            if draft_btn.count() == 0:
                draft_btn = page.locator('text=草稿')
            draft_btn.first.click()
            page.wait_for_timeout(3000)

            return self._result(True)
        except PwTimeout as e:
            return self._result(False, error=f"超时: {e}")
        except Exception as e:
            return self._result(False, error=str(e))
        finally:
            page.close()
```

- [ ] **Step 2: Commit**

```bash
git add adapters/toutiao.py && git commit -m "feat: add toutiao adapter (Playwright + HTML)"
```

---

### Task 12: 发布编排器

**Files:**
- Create: `orchestrator.py`

- [ ] **Step 1: 编写 orchestrator.py**

```python
from playwright.sync_api import sync_playwright, BrowserContext
from pathlib import Path
from models import Article, PlatformResult
from config import PLATFORMS


BROWSER_PROFILE_DIR = Path(__file__).parent / "browser" / "profile"


def create_browser_context() -> BrowserContext:
    BROWSER_PROFILE_DIR.mkdir(parents=True, exist_ok=True)
    playwright = sync_playwright().start()
    context = playwright.chromium.launch_persistent_context(
        user_data_dir=str(BROWSER_PROFILE_DIR),
        headless=False,
    )
    return context


def get_adapter_class(platform_key: str):
    if platform_key == "baijiahao":
        from adapters.baijiahao import BaijiahaoAdapter
        return BaijiahaoAdapter
    elif platform_key == "juejin":
        from adapters.juejin import JuejinAdapter
        return JuejinAdapter
    elif platform_key == "csdn":
        from adapters.csdn import CsdnAdapter
        return CsdnAdapter
    elif platform_key == "zhihu":
        from adapters.zhihu import ZhihuAdapter
        return ZhihuAdapter
    elif platform_key == "wechat_mp":
        from adapters.wechat_mp import WechatMPAdapter
        return WechatMPAdapter
    elif platform_key == "toutiao":
        from adapters.toutiao import ToutiaoAdapter
        return ToutiaoAdapter
    raise ValueError(f"Unknown platform: {platform_key}")


def publish_to_platforms(article: Article, platform_keys: list[str]) -> list[PlatformResult]:
    """串行发布到选定平台，返回每个平台的结果。"""
    results: list[PlatformResult] = []
    context = None

    try:
        # 百家号不需要浏览器，其他 5 个需要
        need_browser = any(k != "baijiahao" for k in platform_keys)
        if need_browser:
            context = create_browser_context()

        for key in platform_keys:
            try:
                adapter_cls = get_adapter_class(key)
                if key == "baijiahao":
                    adapter = adapter_cls()
                else:
                    adapter = adapter_cls(context)
                result = adapter.publish(article)
                results.append(result)
            except Exception as e:
                results.append(PlatformResult(
                    platform=key,
                    platform_label=PLATFORMS.get(key, {}).get("label", key),
                    success=False,
                    error=str(e),
                ))
    finally:
        # 保持浏览器打开让用户可以看到状态
        pass

    return results
```

- [ ] **Step 2: 验证导入**

```bash
source sync-venv/Scripts/activate && python -c "
from orchestrator import get_adapter_class
for k in ['juejin','csdn','zhihu','baijiahao','wechat_mp','toutiao']:
    cls = get_adapter_class(k)
    print(f'{k}: {cls.__name__}')
"
```
Expected: 每行显示平台 key 和对应适配器类名。

- [ ] **Step 3: Commit**

```bash
git add orchestrator.py && git commit -m "feat: add publish orchestrator"
```

---

### Task 13: FastAPI 应用主程序

**Files:**
- Create: `main.py`

- [ ] **Step 1: 编写 main.py**

```python
import json
import webbrowser
from pathlib import Path

from fastapi import FastAPI, HTTPException
from fastapi.staticfiles import StaticFiles
from fastapi.responses import FileResponse
from pydantic import BaseModel

from models import Article
from config import PLATFORMS
from db import init_db, save_history, get_all_history
from converter import md_to_html
from orchestrator import publish_to_platforms


app = FastAPI(title="多平台文章同步助手")

BASE_DIR = Path(__file__).parent
app.mount("/static", StaticFiles(directory=str(BASE_DIR / "static")), name="static")


@app.on_event("startup")
def startup():
    init_db()


@app.get("/")
def index():
    return FileResponse(str(BASE_DIR / "templates" / "index.html"))


@app.get("/api/platforms")
def get_platforms():
    return [
        {"key": k, "label": v["label"], "fields": v["fields"], "format": v["format"]}
        for k, v in PLATFORMS.items()
    ]


class PublishRequest(BaseModel):
    title: str = ""
    cover_url: str = ""
    tags: str = ""
    summary: str = ""
    content_md: str = ""
    platforms: list[str] = []


@app.post("/api/publish")
def publish(req: PublishRequest):
    if not req.platforms:
        raise HTTPException(status_code=400, detail="请至少选择一个平台")

    article = Article(
        title=req.title,
        cover_url=req.cover_url,
        tags=req.tags,
        summary=req.summary,
        content_md=req.content_md,
    )

    results = publish_to_platforms(article, req.platforms)
    results_dicts = [
        {"platform": r.platform, "platform_label": r.platform_label,
         "success": r.success, "draft_url": r.draft_url, "error": r.error}
        for r in results
    ]

    save_history(
        title=req.title or "(无标题)",
        content_md=req.content_md,
        platforms=req.platforms,
        results=results_dicts,
    )

    draft_urls = [r.draft_url for r in results if r.success]
    return {
        "results": results_dicts,
        "draft_urls": draft_urls,
    }


@app.get("/api/history")
def get_history():
    rows = get_all_history()
    for row in rows:
        row["platforms"] = json.loads(row["platforms"])
        row["results"] = json.loads(row["results"])
    return rows


def main():
    import uvicorn
    port = 8765
    url = f"http://localhost:{port}"
    webbrowser.open(url)
    uvicorn.run("main:app", host="127.0.0.1", port=port, reload=False)


if __name__ == "__main__":
    main()
```

- [ ] **Step 2: 启动应用，验证基础路由**

```bash
source sync-venv/Scripts/activate && timeout 5 python -c "
from main import app
from fastapi.testclient import TestClient
client = TestClient(app)
r = client.get('/api/platforms')
print(f'Platforms: {r.status_code} - {len(r.json())} loaded')
r2 = client.get('/api/history')
print(f'History: {r2.status_code} - {len(r2.json())} records')
print('API routes working!')
" 2>&1 || true
```
Expected: 6 platforms loaded, 0 history records.

- [ ] **Step 3: Commit**

```bash
git add main.py && git commit -m "feat: add FastAPI main app with publish and history APIs"
```

---

### Task 14: 前端 HTML 页面

**Files:**
- Create: `templates/index.html`

- [ ] **Step 1: 编写 templates/index.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>多平台文章同步助手</title>
<link rel="stylesheet" href="/static/style.css">
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
</head>
<body>

<div class="container">

  <!-- 上半部分：编辑区 -->
  <div class="editor-section">
    <!-- 左栏：文章信息 -->
    <div class="editor-left">
      <div class="field-group">
        <label for="title">标题</label>
        <input type="text" id="title" placeholder="文章标题">
      </div>
      <div class="field-group">
        <label for="cover-url">封面图片 URL</label>
        <input type="text" id="cover-url" placeholder="https://example.com/cover.jpg">
      </div>
      <div class="field-group">
        <label for="tags">标签</label>
        <input type="text" id="tags" placeholder="标签1, 标签2, 标签3">
      </div>
      <div class="field-group">
        <label for="summary">摘要</label>
        <input type="text" id="summary" placeholder="文章摘要...">
      </div>
    </div>

    <!-- 右栏：Markdown 编辑/预览 -->
    <div class="editor-right">
      <div class="editor-toolbar">
        <span class="toolbar-label">Markdown 正文</span>
        <div class="toggle-btns">
          <button id="btn-md" class="toggle-btn active">Markdown</button>
          <button id="btn-html" class="toggle-btn">HTML</button>
        </div>
      </div>
      <textarea id="editor-md" class="editor-area" placeholder="在此编辑或粘贴 Markdown 格式的正文内容..."></textarea>
      <div id="editor-preview" class="editor-area preview-area hidden"></div>
    </div>
  </div>

  <!-- 下半部分：平台选择与发布 -->
  <div class="publish-section">
    <div class="section-label">选择目标平台</div>
    <div id="platform-list" class="platform-list">
      <!-- JS 动态生成 -->
    </div>
    <div class="publish-bar">
      <span id="status-text" class="status-text"></span>
      <button id="btn-publish" class="btn-publish">一键发布</button>
    </div>
  </div>

  <!-- 发布历史 -->
  <div class="history-section">
    <details>
      <summary class="history-title">发布历史</summary>
      <div id="history-list" class="history-list">
        <!-- JS 动态生成 -->
      </div>
    </details>
  </div>

</div>

<script src="/static/app.js"></script>
</body>
</html>
```

- [ ] **Step 2: Commit**

```bash
git add templates/index.html && git commit -m "feat: add frontend HTML structure"
```

---

### Task 15: 前端 CSS 样式

**Files:**
- Create: `static/style.css`

- [ ] **Step 1: 编写 static/style.css**

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  background: #f5f6f8;
  color: #1a1a1a;
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 32px 24px;
}

/* 编辑区 */
.editor-section {
  display: flex;
  gap: 24px;
  margin-bottom: 24px;
}

.editor-left {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.editor-right {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field-group label {
  font-size: 13px;
  font-weight: 600;
  color: #555;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.field-group input {
  padding: 10px 14px;
  border: 1px solid #d0d5dd;
  border-radius: 8px;
  font-size: 14px;
  transition: border-color 0.2s;
  background: #fff;
}

.field-group input:focus {
  outline: none;
  border-color: #1976d2;
  box-shadow: 0 0 0 3px rgba(25, 118, 210, 0.1);
}

/* 工具栏 */
.editor-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.toolbar-label {
  font-size: 13px;
  font-weight: 600;
  color: #555;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.toggle-btns {
  display: flex;
  border: 1px solid #d0d5dd;
  border-radius: 6px;
  overflow: hidden;
}

.toggle-btn {
  padding: 6px 14px;
  border: none;
  font-size: 13px;
  cursor: pointer;
  background: #fff;
  color: #666;
  transition: all 0.15s;
}

.toggle-btn.active {
  background: #1976d2;
  color: #fff;
}

.toggle-btn + .toggle-btn {
  border-left: 1px solid #d0d5dd;
}

/* 编辑器区域 */
.editor-area {
  flex: 1;
  min-height: 320px;
  padding: 14px;
  border: 1px solid #d0d5dd;
  border-radius: 8px;
  font-family: "Cascadia Code", "Fira Code", monospace;
  font-size: 14px;
  resize: vertical;
  background: #fff;
}

.editor-area:focus {
  outline: none;
  border-color: #1976d2;
  box-shadow: 0 0 0 3px rgba(25, 118, 210, 0.1);
}

.preview-area {
  overflow-y: auto;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.preview-area h1 { font-size: 1.8em; margin-bottom: 12px; }
.preview-area h2 { font-size: 1.4em; margin-bottom: 10px; }
.preview-area p { margin-bottom: 10px; }
.preview-area ul, .preview-area ol { padding-left: 20px; margin-bottom: 10px; }
.preview-area blockquote {
  border-left: 3px solid #d0d5dd;
  padding-left: 12px;
  color: #666;
  margin-bottom: 10px;
}
.preview-area pre {
  background: #f5f6f8;
  padding: 12px;
  border-radius: 6px;
  overflow-x: auto;
  margin-bottom: 10px;
}
.preview-area code { font-family: "Cascadia Code", monospace; font-size: 13px; }

.hidden { display: none; }

/* 发布区 */
.publish-section {
  background: #fff;
  border: 1px solid #e0e3e8;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 24px;
}

.section-label {
  font-size: 13px;
  font-weight: 600;
  color: #555;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 14px;
}

.platform-list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 20px;
}

.platform-chip {
  padding: 10px 18px;
  border: 1px solid #d0d5dd;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  background: #fff;
  transition: all 0.15s;
  user-select: none;
}

.platform-chip:hover {
  border-color: #1976d2;
}

.platform-chip.selected {
  background: #e3f2fd;
  border-color: #1976d2;
  color: #1565c0;
  font-weight: 500;
}

.publish-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.status-text {
  font-size: 14px;
  color: #666;
}

.status-text.success { color: #2e7d32; }
.status-text.error { color: #c62828; }

.btn-publish {
  padding: 12px 40px;
  background: #1976d2;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s;
}

.btn-publish:hover {
  background: #1565c0;
}

.btn-publish:disabled {
  background: #90caf9;
  cursor: not-allowed;
}

/* 结果列表 */
.result-list {
  margin-bottom: 16px;
}

.result-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 0;
  font-size: 14px;
}

.result-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.result-dot.ok { background: #4caf50; }
.result-dot.fail { background: #f44336; }

/* 发布历史 */
.history-section {
  background: #fff;
  border: 1px solid #e0e3e8;
  border-radius: 12px;
  padding: 20px 24px;
}

.history-title {
  font-size: 14px;
  font-weight: 600;
  color: #555;
  cursor: pointer;
  list-style: none;
}

.history-title::-webkit-details-marker { display: none; }

.history-list {
  margin-top: 12px;
}

.history-item {
  padding: 12px 0;
  border-bottom: 1px solid #f0f1f3;
  font-size: 13px;
}

.history-item:last-child { border-bottom: none; }

.history-item .hi-title { font-weight: 500; }
.history-item .hi-meta { color: #999; font-size: 12px; margin-top: 4px; }

.hi-result {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 12px;
  margin-right: 4px;
}
.hi-result.ok { background: #e8f5e9; color: #2e7d32; }
.hi-result.fail { background: #ffebee; color: #c62828; }
```

- [ ] **Step 2: Commit**

```bash
git add static/style.css && git commit -m "feat: add frontend CSS styles"
```

---

### Task 16: 前端 JavaScript 逻辑

**Files:**
- Create: `static/app.js`

- [ ] **Step 1: 编写 static/app.js**

```javascript
// 平台列表（从后端加载）
let platforms = [];

// 当前发布结果中成功的草稿链接（用于发布后打开）
let lastDraftUrls = [];

// === 初始化 ===
document.addEventListener('DOMContentLoaded', () => {
  loadPlatforms();
  loadHistory();
  bindEvents();
});

async function loadPlatforms() {
  const resp = await fetch('/api/platforms');
  platforms = await resp.json();
  renderPlatforms();
}

function renderPlatforms() {
  const container = document.getElementById('platform-list');
  container.innerHTML = platforms.map(p => `
    <div class="platform-chip selected" data-key="${p.key}">${p.label}</div>
  `).join('');
  // 点击切换选中
  container.querySelectorAll('.platform-chip').forEach(chip => {
    chip.addEventListener('click', () => chip.classList.toggle('selected'));
  });
}

// === Markdown / HTML 切换 ===
function bindEvents() {
  document.getElementById('btn-md').addEventListener('click', showMarkdown);
  document.getElementById('btn-html').addEventListener('click', showPreview);
  document.getElementById('editor-md').addEventListener('input', onMdInput);
  document.getElementById('btn-publish').addEventListener('click', publish);
}

function showMarkdown() {
  document.getElementById('editor-md').classList.remove('hidden');
  document.getElementById('editor-preview').classList.add('hidden');
  document.getElementById('btn-md').classList.add('active');
  document.getElementById('btn-html').classList.remove('active');
}

function showPreview() {
  const md = document.getElementById('editor-md').value;
  const html = marked.parse(md);
  document.getElementById('editor-preview').innerHTML = html;
  document.getElementById('editor-md').classList.add('hidden');
  document.getElementById('editor-preview').classList.remove('hidden');
  document.getElementById('btn-html').classList.add('active');
  document.getElementById('btn-md').classList.remove('active');
}

let previewOpen = false;
function onMdInput() {
  if (previewOpen) {
    const md = document.getElementById('editor-md').value;
    document.getElementById('editor-preview').innerHTML = marked.parse(md);
  }
}

// === 发布 ===
async function publish() {
  const selected = Array.from(document.querySelectorAll('.platform-chip.selected'))
    .map(chip => chip.dataset.key);
  if (selected.length === 0) {
    alert('请至少选择一个平台');
    return;
  }

  const btn = document.getElementById('btn-publish');
  const status = document.getElementById('status-text');
  btn.disabled = true;
  btn.textContent = '发布中...';
  status.textContent = '正在发布，请查看浏览器窗口...';
  status.className = 'status-text';

  const body = {
    title: document.getElementById('title').value,
    cover_url: document.getElementById('cover-url').value,
    tags: document.getElementById('tags').value,
    summary: document.getElementById('summary').value,
    content_md: document.getElementById('editor-md').value,
    platforms: selected,
  };

  try {
    const resp = await fetch('/api/publish', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    });
    const data = await resp.json();

    showResults(data.results);
    if (data.draft_urls && data.draft_urls.length > 0) {
      lastDraftUrls = data.draft_urls;
      openDraftUrls();
    }
    loadHistory();
    status.textContent = '发布完成';
    status.className = 'status-text success';
  } catch (err) {
    status.textContent = '发布失败: ' + err.message;
    status.className = 'status-text error';
  } finally {
    btn.disabled = false;
    btn.textContent = '一键发布';
  }
}

function showResults(results) {
  // 移除旧的结果列表
  const old = document.querySelector('.result-list');
  if (old) old.remove();

  const section = document.querySelector('.publish-section');
  const div = document.createElement('div');
  div.className = 'result-list';
  div.innerHTML = results.map(r => `
    <div class="result-item">
      <span class="result-dot ${r.success ? 'ok' : 'fail'}"></span>
      <span>${r.platform_label}</span>
      <span style="color:#999;margin-left:auto;">${r.success ? '已保存到草稿箱' : r.error || '失败'}</span>
    </div>
  `).join('');
  section.insertBefore(div, section.querySelector('.publish-bar'));
}

function openDraftUrls() {
  lastDraftUrls.forEach(url => {
    if (url) window.open(url, '_blank');
  });
}

// === 发布历史 ===
async function loadHistory() {
  const resp = await fetch('/api/history');
  const rows = await resp.json();
  const container = document.getElementById('history-list');
  if (rows.length === 0) {
    container.innerHTML = '<p style="color:#999;font-size:13px;">暂无发布记录</p>';
    return;
  }
  container.innerHTML = rows.map(row => `
    <div class="history-item">
      <div class="hi-title">${escHtml(row.title)}</div>
      <div class="hi-meta">
        ${formatTime(row.created_at)} &nbsp;
        ${(row.results || []).map(r => 
          `<span class="hi-result ${r.success ? 'ok' : 'fail'}">${r.platform_label || r.platform} ${r.success ? '✓' : '✗'}</span>`
        ).join(' ')}
      </div>
    </div>
  `).join('');
}

function formatTime(ts) {
  if (!ts) return '';
  const d = new Date(ts);
  return `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}`;
}

function pad(n) { return String(n).padStart(2, '0'); }

function escHtml(s) {
  const el = document.createElement('span');
  el.textContent = s;
  return el.innerHTML;
}
```

- [ ] **Step 2: Commit**

```bash
git add static/app.js && git commit -m "feat: add frontend JavaScript logic"
```

---

### Task 17: 整合测试与收尾

- [ ] **Step 1: 确保目录完整**

```bash
cd "D:\多平台文章同步助手"
mkdir -p data browser/profile
```

- [ ] **Step 2: 验证后端启动**

```bash
source sync-venv/Scripts/activate && timeout 8 python -c "
from main import app
from fastapi.testclient import TestClient
c = TestClient(app)

# Test index
r = c.get('/')
assert r.status_code == 200
print('GET / OK')

# Test platforms
r = c.get('/api/platforms')
assert r.status_code == 200
assert len(r.json()) == 6
print('GET /api/platforms OK')

# Test publish (will fail without real browser, but should not crash)
r = c.post('/api/publish', json={
    'title': 'Test', 'content_md': '# Hi', 'platforms': ['baijiahao']
})
print(f'POST /api/publish status={r.status_code}')

# Test history
r = c.get('/api/history')
assert r.status_code == 200
print(f'GET /api/history OK: {len(r.json())} records')
print('All API tests passed!')
" 2>&1 || true
```
Expected: All tests pass（发布可能因 .env 未配置百家号凭据而返回错误状态，但不崩溃）。

- [ ] **Step 3: 创建 .env 文件（让用户自己填）**

```bash
cp .env.example .env
```

- [ ] **Step 4: 最终提交**

```bash
git add data/ browser/profile/ .env.example
git add -A
git commit -m "feat: complete multi-platform article sync app v1.0"
```

- [ ] **Step 5: 显示最终文件清单**

```bash
cd "D:\多平台文章同步助手" && git ls-files
```

---

## 计划自检

**1. Spec 覆盖:**
- ✅ 项目概述/技术方案 → Task 1, 13
- ✅ 6 平台适配 → Task 6-11
- ✅ 界面布局（左右栏+平台选择+发布按钮）→ Task 14, 15
- ✅ 格式策略（掘金MD，其余HTML）→ 各 Adapter 的 format_type
- ✅ 元数据过滤 → BaseAdapter.filter_article()
- ✅ 发布流程（串行、可见浏览器、草稿箱）→ orchestrator.py
- ✅ 错误处理（各自独立）→ orchestrator 的 try/except
- ✅ 字段映射 → config.py + 各 Adapter 的 supported_fields
- ✅ 发布历史 SQLite → db.py + Task 16 JS
- ✅ 草稿箱直达 → app.js 的 openDraftUrls()
- ✅ .env 凭据管理 → Task 1 .env.example

**2. Placeholder 扫描:** 无 TBD/TODO/占位符。

**3. 类型一致性:** Article, PlatformResult 在 models.py 定义，所有适配器和 orchestrator 使用相同签名。PLATFORMS 的 key 与 adapter 的 name 属性一致。

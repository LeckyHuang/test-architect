# Playbook · 后端服务 / 全栈（含 ToB 企业应用）

最常见的类型。三层都能较好覆盖。

---

## 代码层（复用，不另造）

按技术栈跑项目**已有**命令，捕获 stdout+stderr+退出码：

- Node/TS：读 `package.json` scripts → `lint` / `typecheck` / `tsc --noEmit` / `build` / `test`
- Python：`ruff`/`flake8` / `mypy` / `pytest`（项目已有的）
- 有 `Makefile` 则优先 `make lint` / `make test`

没有就跳过该项，**不要硬塞一套新的 lint 配置进去**。

---

## 功能层（生成脚本）

**技术栈选择：** Python → pytest + httpx；Node/TS → Jest + axios/supertest；混合以后端主栈为准。

**目录：**
```
_qa/YYYY-MM-DD/
├── conftest.py        # 配置、fixture（Python）
├── test_auth.py       # 按模块分文件
├── test_{module}.py
└── run_tests.sh       # 一键执行，输出 JSON
```

**脚本规范（pytest 示例）：**
```python
import os, httpx, pytest

BASE_URL = os.getenv("QA_BASE_URL", "http://localhost:8000")

class TestAuth:
    def test_login_success(self, client):
        """正确凭证应返回 200 和 token"""
        resp = client.post("/api/auth/login", json={
            "username": os.getenv("TEST_USER", ""),
            "password": os.getenv("TEST_PASS", "")
        })
        assert resp.status_code == 200
        data = resp.json()
        assert "token" in data or "access_token" in data

    def test_login_wrong_password(self, client):
        resp = client.post("/api/auth/login", json={
            "username": os.getenv("TEST_USER", ""),
            "password": "deliberately_wrong_password_for_testing"
        })
        assert resp.status_code in (401, 403)

class TestAIChat:
    def test_send_message_returns_response(self, auth_client):
        """只验结构，完整响应存报告供人工判断质量"""
        resp = auth_client.post("/api/chat", json={"message": "你好，请介绍一下你自己"})
        assert resp.status_code == 200
        data = resp.json()
        assert any(k in data for k in ("content", "message", "reply"))
        pytest.ai_responses = getattr(pytest, "ai_responses", [])
        pytest.ai_responses.append({"test": "send_message", "input": "你好...", "output": data})
```

**conftest.py 职责：** 管理 Base URL；提供已登录 `auth_client` fixture；收集 AI 响应供报告；服务未启动时给清晰错误而非静默失败。

**run_tests.sh：**
```bash
#!/bin/bash
TEST_DATE=$(date +%Y-%m-%d)
RUN_TS=$(date +%Y-%m-%d_%H-%M)
mkdir -p _qa/reports
pytest "_qa/$TEST_DATE/" -v --tb=short \
  --json-report --json-report-file="_qa/reports/result_$RUN_TS.json" \
  2>&1 | tee "_qa/reports/console_$RUN_TS.txt"
```

---

## 体验层

有前端时：委托 `webapp-testing`（Playwright）测核心流程并截图——登录、主路径表单提交、关键页面渲染。截图存 `_qa/YYYY-MM-DD/screenshots/`，附报告。

测不了的（视觉细节、手感、AI 内容质量）→ 写进人工清单。

---

## 增量聚焦

变更只动了某几个路由/服务时，功能层只针对受影响端点 + 其直接调用方生成用例，不必全端点重测（除非用户要全量）。

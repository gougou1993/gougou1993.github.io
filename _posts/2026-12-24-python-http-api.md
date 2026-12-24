---
title: HTTP 与 API 实战
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, HTTP, API]
---

这是「Python 教程系列」卷四第 1 篇。前面讲了语言、异步、标准库与工程，现在开始把它们用起来。HTTP 客户端是 Python 最常见的实战场景——调 REST API、抓公开数据、对接第三方服务。

Python 标准库有 `urllib.request`，但日常更推荐 `httpx`：API 现代、同时支持同步与异步、超时与连接池默认合理。

## 安装与第一次请求

```bash
uv init api-demo && cd api-demo
uv add httpx
```

```python
import httpx

resp = httpx.get("https://api.github.com/repos/python/cpython", timeout=10)
resp.raise_for_status()      # 4xx/5xx 抛 HTTPStatusError
data = resp.json()
print(data["full_name"], data["stargazers_count"])
```

和 [JavaScript 的 fetch]({{ '/posts/javascript-fetch-cors/' | relative_url }})一样，**HTTP 错误状态不会自动抛异常**，必须 `raise_for_status()` 或检查 `resp.status_code`。

### 常用请求

```python
params = {"q": "python", "page": 1}
resp = httpx.get("https://api.github.com/search/repositories", params=params)

resp = httpx.post(
    "https://httpbin.org/post",
    json={"name": "Ada"},          # 自动设 Content-Type: application/json
    headers={"Authorization": "Bearer <token>"},
)
```

`params` 自动编码查询串，`json=` 自动序列化并设置请求头，别手动拼 URL 或 `json.dumps`。

## 复用客户端与连接池

反复 `httpx.get()` 每次都新建连接。批量请求时用 `Client`：

```python
with httpx.Client(
    base_url="https://api.github.com",
    timeout=10,
    headers={"Accept": "application/vnd.github+json"},
) as client:
    r1 = client.get("/repos/python/cpython")
    r2 = client.get("/repos/pallets/flask")
```

`Client` 复用 TCP 连接、共享默认配置，还能用 `base_url` 简化路径。`with` 保证关闭连接池。

## 超时与重试

超时分连接、读取、写入、池四阶段，可以整体设也可分别设：

```python
timeout = httpx.Timeout(connect=3.0, read=10.0, write=5.0, pool=3.0)
```

配合卷一第 3 篇的 `call_with_retry` 思路，只重试瞬时故障：

```python
import httpx
import time

def is_retryable(exc):
    if isinstance(exc, httpx.TimeoutException):
        return True
    if isinstance(exc, httpx.HTTPStatusError):
        return exc.response.status_code >= 500 or exc.response.status_code == 429
    return isinstance(exc, httpx.TransportError)

def get_json(client, url, *, retries=2):
    for attempt in range(retries + 1):
        try:
            resp = client.get(url)
            resp.raise_for_status()
            return resp.json()
        except (httpx.HTTPError, ValueError) as exc:
            if attempt >= retries or not is_retryable(exc):
                raise
            time.sleep(0.2 * 2 ** attempt)
```

4xx 客户端错误不重试（重试也不会成功），5xx 和 429 才值得指数退避。

## 异步并发请求

批量拉取时用 `AsyncClient` + `asyncio.Semaphore`（见[异步编程]({{ '/posts/python-asyncio/' | relative_url }})）：

```python
import asyncio
import httpx

async def fetch_all(urls, limit=5):
    sem = asyncio.Semaphore(limit)
    async with httpx.AsyncClient(timeout=10) as client:
        async def one(url):
            async with sem:
                resp = await client.get(url)
                resp.raise_for_status()
                return resp.json()
        return await asyncio.gather(*(one(u) for u in urls))

results = asyncio.run(fetch_all(urls))
```

同步版用 `concurrent.futures.ThreadPoolExecutor` 也能并发：

```python
from concurrent.futures import ThreadPoolExecutor

with httpx.Client(timeout=10) as client, ThreadPoolExecutor(max_workers=5) as pool:
    results = list(pool.map(lambda u: client.get(u).json(), urls))
```

I/O 密集用线程池或 asyncio；CPU 密集用进程池。

## 分页抓取

很多 API 返回分页数据，把它封装成生成器（卷二第 1 篇）很自然：

```python
def iter_repos(client, query, max_pages=3):
    for page in range(1, max_pages + 1):
        resp = client.get("/search/repositories", params={"q": query, "page": page})
        resp.raise_for_status()
        items = resp.json()["items"]
        if not items:
            return
        yield from items
```

调用方 `for repo in iter_repos(...)` 逐项消费，不用一次把全部页读进内存。

## 认证与敏感信息

| 方式 | 用法 |
| --- | --- |
| Bearer Token | `headers={"Authorization": f"Bearer {token}"}` |
| API Key 查询参数 | `params={"api_key": key}` |
| Basic Auth | `auth=(user, password)` |
| Cookie / Session | `client.cookies` |

Token 从环境变量读，绝不写进代码或提交：

```python
import os
token = os.environ["GITHUB_TOKEN"]
```

```bash
export GITHUB_TOKEN="..."
```

生产环境用密钥管理服务或 CI Secret（呼应[插件安全与权限边界]({{ '/posts/dsh-plugin-security/' | relative_url }})里"敏感信息不落地"的原则）。

## 错误处理

```python
try:
    resp = client.get(url)
    resp.raise_for_status()
except httpx.TimeoutException:
    print("请求超时")
except httpx.HTTPStatusError as e:
    print(f"HTTP {e.response.status_code}")
except httpx.RequestError as e:
    print(f"网络错误：{e}")
```

`httpx.TimeoutException` 与 `HTTPStatusError` 都继承自 `httpx.HTTPError`，按需要选择捕获粒度。响应 `resp.json()` 解析失败还会抛 `json.JSONDecodeError`，别忘了 API 有时返回 HTML 错误页。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷四 · 本篇 | HTTP 与 API 实战 |
| 卷四 · 后续 | 数据处理实战、用 Python 写一个 AI 小工具（待发布） |
| 卷三 · 前篇 | [打包与项目结构]({{ '/posts/python-packaging/' | relative_url }}) |
| 卷二 · 相关 | [异步编程：asyncio]({{ '/posts/python-asyncio/' | relative_url }}) |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**不检查 HTTP 状态码**。`resp.json()` 可能解析错误页或返回脏数据，一律 `raise_for_status()`。

**每次请求新建 Client**。批量请求复用 `Client` / `AsyncClient`。

**无超时**。网络故障时不设超时会永久挂起。

**所有错误都重试**。4xx 不重试，只重试超时、5xx、429。

**无并发上限**。批量请求用 Semaphore 或线程池限流，别压垮对方。

**Token 写进源码**。用环境变量或 Secret 管理。

## 小结

HTTP 实战的核心：

- 用 `httpx` 而非标准库 `urllib`，API 现代且同步/异步统一
- `params` / `json` 传参，手动 `raise_for_status()` 检查状态码
- 复用 `Client` 连接池，设置合理超时
- 只重试瞬时故障（超时、5xx、429），指数退避
- 批量请求用 `AsyncClient` + `Semaphore` 或线程池限流
- 分页用生成器惰性产出，认证信息走环境变量

下一篇处理另一类高频任务：数据清洗与转换。

想深入的话，从这几个地方入手：

- [httpx 官方文档](https://www.python-httpx.org/)
- [Real Python: Fetching Data From APIs](https://realpython.com/python-requests/)
- [JavaScript 并发请求与重试工具]({{ '/posts/javascript-concurrency-tool/' | relative_url }})——对照两种语言的实现

---
title: 异步编程：asyncio
date: 2026-12-24 13:52:00 +0800
categories: [技术教程]
tags: [Python, asyncio, 异步]
---

这是「Python 教程系列」卷二收官篇。Python 的 `asyncio` 和 [JavaScript 的事件循环]({{ '/posts/javascript-event-loop/' | relative_url }})思路相似：单线程上通过事件循环调度大量并发 I/O，避免为每个请求开线程。

## 协程基础

```python
import asyncio

async def say_after(delay, message):
    await asyncio.sleep(delay)
    print(message)

async def main():
    print("start")
    await say_after(1, "hello")
    await say_after(1, "world")
    print("end")

asyncio.run(main())
```

- `async def` 定义**协程函数**，调用它返回协程对象，不立即执行
- `await` 暂停当前协程，把控制权交回事件循环，直到等待的 awaitable 完成
- `asyncio.run()` 启动事件循环并运行入口协程（每个程序通常只调用一次）

`await asyncio.sleep(1)` 不会阻塞线程，期间事件循环可以跑别的协程；而 `time.sleep(1)` 会真的卡住整个线程。

## 并发执行

顺序等待两个协程是串行的：

```python
await say_after(1, "a")
await say_after(1, "b")   # 总耗时约 2 秒
```

用 `asyncio.gather` 并发：

```python
await asyncio.gather(
    say_after(1, "a"),
    say_after(1, "b"),
)   # 总耗时约 1 秒
```

`gather` 返回各协程结果的有序列表；任一协程抛错会传播，但其他协程仍在跑（除非取消）。

### Task 与 create_task

```python
async def main():
    task = asyncio.create_task(say_after(1, "background"))
    # 这里可以继续执行别的逻辑
    await asyncio.sleep(0.5)
    print("主干工作")
    await task
```

`create_task` 把协程包装成 **Task** 并立即排入事件循环，实现"发射后稍后等"。适合后台任务与并发启动。

## 超时与取消

```python
try:
    await asyncio.wait_for(fetch_data(), timeout=3.0)
except TimeoutError:
    print("超时了")
```

`asyncio.wait_for` 超时会**取消**内部协程（不像 JS 里 `Promise.race` 默认不取消），被取消的协程会收到 `asyncio.CancelledError`：

```python
async def worker():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("收到取消，做清理")
        raise        # 通常重新抛出
```

`finally` 块适合释放资源：

```python
async def worker():
    conn = await open_conn()
    try:
        await conn.read()
    finally:
        await conn.close()
```

## 并发上限：Semaphore

和[ JavaScript 并发实战]({{ '/posts/javascript-concurrency-tool/' | relative_url }})一样，不能无限制并发：

```python
async def fetch_one(sem, client, url):
    async with sem:                 # 最多同时 N 个
        resp = await client.get(url)
        resp.raise_for_status()
        return resp.json()

async def batch_fetch(urls, limit=5):
    sem = asyncio.Semaphore(limit)
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(
            *(fetch_one(sem, client, url) for url in urls)
        )
```

`asyncio.Semaphore` 是异步锁，配合 `async with` 限制并发度，保护下游服务。

## 阻塞代码怎么办

asyncio 是单线程事件循环，**任何同步阻塞调用都会卡住所有协程**：

```python
# ❌ 在 async 函数里做同步耗时 I/O
async def bad():
    return requests.get("https://example.com")   # 阻塞整个事件循环
```

处理方式：

| 场景 | 方案 |
| --- | --- |
| 有异步库 | 用 `httpx.AsyncClient`、`aiofiles` 等 |
| 只有同步库 | `await asyncio.to_thread(blocking_func)` |
| CPU 密集计算 | `ProcessPoolExecutor` 或多进程 |

```python
result = await asyncio.to_thread(heavy_sync_parse, data)
```

`to_thread` 把同步函数丢进线程池，不阻塞事件循环（3.9+）。

## 异步上下文管理器与迭代器

- `async with`：异步上下文管理器（`__aenter__` / `__aexit__`）
- `async for`：异步迭代器（`__aiter__` / `__anext__`）

```python
async with httpx.AsyncClient() as client:
    async with client.stream("GET", url) as resp:
        async for chunk in resp.aiter_bytes():
            process(chunk)
```

适合流式下载大模型响应、处理大文件等场景（呼应 [RAG 与 MCP 教程]({{ '/posts/rag-tutorial/' | relative_url }})里的流式输出）。

## 与 JavaScript 异步模型的对照

| | Python asyncio | JavaScript |
| --- | --- | --- |
| 并发原语 | 协程（`async def`）+ Task | Promise + async/await |
| 启动 | `asyncio.run()` | 事件循环由宿主自动驱动 |
| 并发等待 | `asyncio.gather()` | `Promise.all()` |
| 后台任务 | `create_task()` | 直接调用（Promise 立即开始） |
| 取消 | `CancelledError` | `AbortController` |
| 并发限制 | `asyncio.Semaphore` | 手写并发池 |

最大差异：**Python 协程在 `create_task()` / `gather()` 之前不执行**，而 JS 的 Promise 在函数被调用时就已开始。理解这一点能避免很多困惑。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷二 · 前一篇 | [类型注解与静态检查]({{ '/posts/python-typing/' | relative_url }}) |
| 卷二 · 本篇 | 异步编程：asyncio |
| 卷三 · 下一篇 | 文件、路径与编码（待发布） |
| 总览 | [Python 学习路线总览]({{ '/posts/python-roadmap/' | relative_url }}) |
| 导航页 | [Python 系列]({{ '/python/' | relative_url }}) |

## 踩坑与最佳实践

**在协程里调同步阻塞 I/O**。用异步库或 `asyncio.to_thread`。

**`time.sleep` 当 `asyncio.sleep`**。前者冻结整个事件循环。

**创建 Task 却从不 await**。可能被垃圾回收，异常也无人接收；保存引用并等待。

**`gather` 无限制并发**。用 `Semaphore` 限流。

**吞掉 `CancelledError`**。它继承自 `BaseException`，清理后应重新抛出。

**每个函数都加 `async`**。只有真正做 I/O 等待的才需要，纯计算用普通函数。

## 小结

asyncio 的核心是**在单线程事件循环上用协程做并发 I/O**：

- `async def` / `await` 定义与等待协程，`asyncio.run()` 启动
- `gather` 并发等待，`create_task` 后台启动，`Semaphore` 限制并发
- `wait_for` 超时并取消，协程捕获 `CancelledError` 做清理
- 绝不在事件循环里做同步阻塞；用异步库、`to_thread` 或多进程
- 与 JS 的关键差别：Python 协程要被调度才开始执行

卷二「进阶特性」四篇到此结束。卷三转向标准库与工程：文件、路径、测试、打包。

想深入的话，从这几个地方入手：

- [Python asyncio 官方文档](https://docs.python.org/zh-cn/3/library/asyncio.html)
- [Real Python: Async IO in Python](https://realpython.com/async-io-python/)
- [JavaScript 事件循环与并发模型]({{ '/posts/javascript-event-loop/' | relative_url }})——对照阅读

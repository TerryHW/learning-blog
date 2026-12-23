# Tkinter 多线程防界面卡死 · 使用手册

> 适用环境：Python 3.8+ / tkinter 标准库 / Windows、macOS、Linux
> 整理日期：2026-12-07
> 文档定位：**速查表 + 入门到进阶教程 + 可直接复制的代码模板**
> 阅读建议：赶时间直接看第 0 节和第 6 节；第一次用从第 1 节顺读；遇到问题查第 5 节。

---

## 目录

- [0. 一页速查](#0-一页速查)
- [1. 界面为什么会卡死](#1-界面为什么会卡死)
- [2. 核心 API 逐个说明（含最小示例）](#2-核心-api-逐个说明含最小示例)
- [3. 从入门到进阶：8 个方案（每个配完整可运行案例）](#3-从入门到进阶8-个方案每个配完整可运行案例)
  - [方案 1：Thread + Queue 单结果（最小可用）](#方案-1thread--queue-单结果最小可用)
  - [方案 2：Thread + Queue + 消息协议（生产标准）](#方案-2thread--queue--消息协议生产标准)
  - [方案 3：after(0, ...) 从子线程投递（极简写法）](#方案-3after0--从子线程投递极简写法)
  - [方案 4：ThreadPoolExecutor + Future（并发与超时）](#方案-4threadpoolexecutor--future并发与超时)
  - [方案 5：可复用封装（装饰器与 Worker 类）](#方案-5可复用封装装饰器与-worker-类)
  - [方案 6：asyncio 与 tkinter 桥接](#方案-6asyncio-与-tkinter-桥接)
  - [方案 7：ProcessPoolExecutor（CPU 密集型）](#方案-7processpoolexecutorcpu-密集型)
  - [方案 8：取消、超时与优雅退出](#方案-8取消超时与优雅退出)
- [4. 方案对比与选型决策](#4-方案对比与选型决策)
- [5. 常见坑与排查清单](#5-常见坑与排查清单)
- [6. 复制即用：生产级完整模板](#6-复制即用生产级完整模板)
- [7. PyInstaller 打包注意事项](#7-pyinstaller-打包注意事项)
- [8. 附录：术语与参考](#8-附录术语与参考)

---

## 0. 一页速查

### 0.1 三条铁律

1. **只有创建 `tk.Tk()` 的那条线程（主线程）可以碰任何 tkinter 对象。**
   包括 `Label.config()`、`Text.insert()`、`StringVar.set()`、`messagebox.showinfo()`、`root.update()`、`ttk.Progressbar.step()`。底层 Tcl 解释器绑定在创建它的线程上，不保证跨线程安全。
2. **耗时任务必须移出按钮回调。** 回调只做三件事：禁用按钮、启动后台任务、立刻返回。
3. **回传数据走队列**：子线程 `queue.put()` → 主线程 `root.after()` 轮询 `get_nowait()` → 主线程更新 UI。

### 0.2 背下来的最小模板

```python
import queue, threading, tkinter as tk

q = queue.Queue()                                   # 线程安全的信箱

def job():                                          # 子线程：只写队列
    result = do_something_slow()
    q.put(("done", result))

def on_click():                                     # 主线程：立即返回
    btn.config(state="disabled")
    threading.Thread(target=job, daemon=True).start()

def poll():                                         # 主线程：唯一改 UI 的地方
    try:
        tag, data = q.get_nowait()
        if tag == "done":
            label.config(text=data)
            btn.config(state="normal")
    except queue.Empty:
        pass
    root.after(50, poll)                            # 继续下一轮

root.after(50, poll)                                # 启动轮询
```

### 0.3 场景选型速查

| 你的场景 | 用哪个方案 | 核心写法 |
| --- | --- | --- |
| 只要一个最终结果，内部小工具 | 方案 1 / 方案 3 | `Thread` + 一次 `put` |
| 要进度条、日志、多阶段状态、异常上报 | **方案 2（首选）** | 消息协议 `(tag, payload)` |
| 多个任务并发、要拿返回值、要超时 | 方案 4 | `ThreadPoolExecutor` + `Future` |
| 多个窗口/多个按钮都要用，想复用 | 方案 5 | `@threaded` 装饰器 / `Worker` 类 |
| 已有 `aiohttp` / asyncio 异步代码 | 方案 6 | 独立线程跑 event loop |
| 纯 CPU 计算、图像处理、大循环 | 方案 7 | `ProcessPoolExecutor` |
| 需要「取消」按钮、关窗时收尾 | 方案 8 | `threading.Event` + `WM_DELETE_WINDOW` |

### 0.4 一句话判断该不该开线程

> 只要回调里出现 `time.sleep`、`requests.get`、大文件读写、数据库查询、`for` 超过十万次、模型推理——就该开线程（CPU 密集改开进程）。

---

## 1. 界面为什么会卡死

### 1.1 mainloop 是单线程事件循环

tkinter 启动后，`root.mainloop()` 在主线程里跑一个无限循环，不断从事件队列取出事件（重绘、鼠标、键盘、定时器）并分发给对应回调。**按钮回调也在这条线程上同步执行**。

```python
def on_click():
    time.sleep(5)      # 这 5 秒里，mainloop 被占住
    label.config(text="完成")

root.mainloop()        # 期间不处理任何重绘与点击
```

后果：窗口不重绘、按钮按不动、拖动窗口变成白屏，Windows 上还会出现「未响应」。

### 1.2 原理示意

```mermaid
flowchart LR
    A[用户点击] --> B[按钮回调进入 mainloop]
    B --> C{回调里是否有耗时操作}
    C -->|有| D[事件循环被占住]
    D --> E[重绘 / 新点击排队等待]
    E --> F[界面卡死 未响应]
    C -->|没有 立即返回| G[mainloop 继续取事件]
    G --> H[界面持续响应]
    B -.->|耗时部分交给工作线程| I[工作线程执行]
    I -.-> J[Queue 回传结果]
    J -.-> G
```

### 1.3 三种「看起来像解法」的错误做法

| 错误做法 | 为什么不行 |
| --- | --- |
| 在回调里 `time.sleep()` / 直接跑耗时函数 | 就是卡死本身 |
| 循环里反复 `root.update()` 或 `update_idletasks()` | 造成**事件循环重入**：用户可能在任务中途再次点按钮，回调嵌套、状态错乱，极难调试 |
| 在子线程里直接 `label.config(...)` / `var.set(...)` | Tcl 解释器非线程安全。轻则 `RuntimeError: main thread is not in main loop`，重则随机崩溃或界面静默不刷新 |

### 1.4 正确模型的时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as 主线程 mainloop
    participant W as 工作线程
    participant Q as queue.Queue
    U->>M: 点击按钮
    M->>M: 禁用按钮
    M->>W: Thread.start()
    M-->>U: 回调立即返回 界面继续响应
    loop 每 50ms
        M->>Q: after() 轮询 get_nowait()
    end
    W->>Q: put("progress", 30)
    Q-->>M: 取出消息
    M->>M: 更新 Progressbar / Label
    W->>Q: put("done", result)
    Q-->>M: 取出消息
    M->>M: 恢复按钮 显示结果
```

---

## 2. 核心 API 逐个说明（含最小示例）

### 2.1 `threading.Thread`

```python
threading.Thread(target=fn, args=(a, b), kwargs={}, daemon=True, name="worker")
```

| 参数 / 方法 | 说明 |
| --- | --- |
| `target` | 在工作线程里执行的函数 |
| `args` / `kwargs` | 传给 target 的参数，必须是元组 / 字典 |
| `daemon=True` | 主进程退出时该线程被强制结束。GUI 辅助线程一般设为 True，但**不要在 daemon 线程里写文件、提交数据库事务** |
| `.start()` | 启动，异步返回，不阻塞调用方 |
| `.join(timeout)` | 阻塞等待——**GUI 线程里绝对不要用**，会把界面卡住 |
| `.is_alive()` | 查询是否仍在运行，非阻塞，可用于状态显示 |

最小示例：

```python
import threading, time

def job(n, label=""):
    for i in range(n):
        time.sleep(0.5)
        print(label, i)

t = threading.Thread(target=job, args=(5,), kwargs={"label": "tick"}, daemon=True)
t.start()
print("主线程继续执行，不等待 job 结束")
```

要点：`start()` 只负责「发车」，绝不能写成 `job()` 直接调用，也不要 `join()`。

### 2.2 `queue.Queue`（线程安全的信箱）

```python
import queue
q = queue.Queue(maxsize=0)     # 0 表示无界
```

| 方法 | 线程 | 行为 |
| --- | --- | --- |
| `q.put(item)` | 子线程 | 放入消息，队列满时阻塞 |
| `q.put_nowait(item)` | 子线程 | 非阻塞版，满则抛 `queue.Full` |
| `q.get()` | 主线程 | 阻塞取出——**GUI 里不要用** |
| `q.get_nowait()` | 主线程 | 非阻塞取出，空则抛 `queue.Empty`，配合 `after` 轮询 |
| `q.empty()` / `q.qsize()` | 任意 | 仅作参考，多线程下不是可靠判据 |
| `q.task_done()` / `q.join()` | 任意 | 配合多个消费者计数，GUI 场景很少用 |

最小示例：

```python
import queue
q = queue.Queue()
q.put(("progress", 40))
try:
    tag, value = q.get_nowait()
    print(tag, value)          # progress 40
except queue.Empty:
    print("本次轮询没有新消息")
```

要点：`Queue` 是**线程安全但非进程安全**的；跨进程要用 `multiprocessing.Queue` 或 `Manager().Queue()`（见方案 7）。

### 2.3 `Widget.after()` / `after_cancel()` / `after_idle()`

```python
after_id = root.after(ms, callback, *args)   # ms 毫秒后在主线程调用 callback
root.after_cancel(after_id)                  # 取消尚未触发的定时器
root.after_idle(callback)                    # 事件队列空闲时立刻执行
```

| 用法 | 含义 |
| --- | --- |
| `after(50, poll)` | 50ms 后轮询一次；在 `poll` 末尾再 `after` 一次即形成循环 |
| `after(0, fn, arg)` | 把 `fn` 投递到主线程事件队列，常用于从其他线程「跳回」主线程（见方案 3 的安全边界） |
| `after_cancel(aid)` | 窗口销毁、任务结束时务必取消，否则可能对已销毁组件回调而报 `TclError` |
| `after_idle(fn)` | 比 `after(0)` 更靠后，等当前事件处理完再执行 |

最小示例（轮询循环）：

```python
counter = 0
def tick():
    global counter
    counter += 1
    label.config(text=f"已运行 {counter} 次")
    aid = root.after(1000, tick)      # 保存 id 便于取消
root.after(1000, tick)
```

要点：`after` 的回调**一定在 GUI 主线程执行**，这是它成为「回主线程唯一通道」的原因。轮询间隔推荐 30–100ms：太小浪费 CPU，太大进度显示有延迟感。

### 2.4 变量类 `StringVar` / `IntVar` / `DoubleVar` / `BooleanVar`

```python
var = tk.StringVar(value="初始文本")
ttk.Label(root, textvariable=var).pack()
var.set("新文本")        # 只能在主线程调用
var.get()               # 读也建议在主线程
```

要点：`var.set()` 会间接触发 Tcl 解释器更新所有绑定组件，**和直接改组件一样不允许在子线程调用**。子线程只能通过 `Queue` 把新字符串送回来，由主线程 `set()`。

### 2.5 `threading.Event`（取消标志）

```python
stop = threading.Event()
stop.is_set()      # 查询是否被要求停止
stop.set()         # 主线程点「取消」时调用
stop.wait(0.1)     # 带超时的等待，可替代 time.sleep 以便及时响应取消
```

最小示例：

```python
def job(stop, q):
    for i in range(100):
        if stop.is_set():
            q.put(("cancelled", None))
            return
        stop.wait(0.1)              # 可被中断的 sleep
        q.put(("progress", i + 1))
```

要点：这是**唯一推荐的取消方式**。Python 无法安全地强杀线程，不要试图用 `ctypes` 抛异常去终止线程。

### 2.6 `concurrent.futures.ThreadPoolExecutor` 与 `Future`

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
pool = ThreadPoolExecutor(max_workers=4)
future = pool.submit(fn, arg1, arg2)
```

| 方法 | 说明 |
| --- | --- |
| `submit(fn, *args)` | 提交任务，立刻返回 `Future`，不阻塞 |
| `fut.done()` | 非阻塞查询是否完成，适合 `after` 轮询 |
| `fut.result(timeout=None)` | **阻塞**取结果；GUI 线程里只在 `done()` 为 True 后调用，或 `timeout=0` |
| `fut.exception()` | 取异常对象，不抛出 |
| `fut.cancel()` | 仅对**尚未开始**排队的任务有效，运行中的任务取消不掉 |
| `fut.add_done_callback(cb)` | 完成后回调，**在执行任务的工作线程里同步调用**，因此回调里必须 `after(0, ...)` 切回主线程 |
| `as_completed(futs)` | 阻塞迭代——GUI 里不要用，改用 `after` 逐个 `done()` 检查 |
| `pool.shutdown(wait=False)` | 程序退出时调用；`wait=True` 会阻塞 |


### 2.7 `ProcessPoolExecutor` / `multiprocessing`

```python
from concurrent.futures import ProcessPoolExecutor
import multiprocessing
```

- 纯 Python 的 CPU 密集计算受 **GIL** 限制，开线程提速有限，改用多进程。
- `submit` 的函数与参数必须**可被 pickle**：定义在模块顶层，不能是 lambda、内部函数、绑定了不可序列化对象的方法。
- Windows 下必须有 `if __name__ == "__main__":` 保护；PyInstaller 打包后还要 `multiprocessing.freeze_support()`。
- `ProcessPoolExecutor` 返回的 `Future` 本身跨进程可用，**不必再建 `multiprocessing.Queue`**，直接 `after` 轮询 `fut.done()` 即可。

### 2.8 `root.protocol("WM_DELETE_WINDOW", handler)`

```python
def on_close():
    if worker.running and not messagebox.askyesno("确认", "任务还在运行，确定退出？"):
        return
    root.after_cancel(poll_id)      # 停掉轮询
    pool.shutdown(wait=False)
    root.destroy()
root.protocol("WM_DELETE_WINDOW", on_close)
```

要点：点窗口右上角关闭按钮时，默认直接 `destroy()`。若后台任务仍在跑，`daemon=True` 会被瞬间掐断；需要清理资源或提示用户时，必须接管这个协议。

### 2.9 一张对照表：哪些调用能在子线程做

| 操作 | 子线程 | 主线程 |
| --- | --- | --- |
| 计算、`requests.get`、读写文件、数据库查询 | 允许 | 不推荐（会卡） |
| `queue.Queue.put()` | 允许 | 允许 |
| `threading.Event.set()` | 允许 | 允许 |
| `Future.result()`（已 done） | 允许 | 允许 |
| `Label.config()` / `StringVar.set()` / `Text.insert()` | **禁止** | 允许 |
| `messagebox.*` / `filedialog.*` | **禁止** | 允许 |
| `root.update()` / `root.after_cancel()` | 不推荐 | 允许 |
| `root.after(0, fn)` | 有争议，见方案 3 | 允许 |

---

## 3. 从入门到进阶：8 个方案（每个配完整可运行案例）

### 方案 1：Thread + Queue 单结果（最小可用）

**适用**：一次性任务、只要一个最终结果、脚本或内部小工具。
**核心**：子线程只 `put` 一次，主线程 `after` 轮询到消息后停止轮询。

```python
import threading, queue, time, tkinter as tk
from tkinter import ttk

def heavy_job(out: queue.Queue):
    """工作线程：只做耗时活，只写队列，绝不碰 UI"""
    time.sleep(3)                          # 模拟网络请求 / 文件处理
    out.put("完成：3 秒耗时任务结束")

def start_task(q, btn, var):
    btn.config(state="disabled")           # 防重复点击
    var.set("处理中…")
    threading.Thread(target=heavy_job, args=(q,), daemon=True).start()
    # 回调到此立刻返回，mainloop 继续跑

def poll(q, btn, var, root):
    try:
        result = q.get_nowait()
    except queue.Empty:
        root.after(50, poll, q, btn, var, root)   # 没消息，继续等
        return
    var.set(result)                        # 以下都在主线程
    btn.config(state="normal")

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 1 · 最小可用")
    root.geometry("320x140")
    q = queue.Queue()
    var = tk.StringVar(value="等待开始")
    btn = ttk.Button(root, text="开始 3 秒任务")
    btn.config(command=lambda: start_task(q, btn, var))
    btn.pack(padx=20, pady=14)
    ttk.Label(root, textvariable=var).pack(padx=20, pady=8)
    root.after(50, poll, q, btn, var, root)
    root.mainloop()
```

逐行要点：

- `heavy_job` 里没有出现任何 `root` / `var` / `btn`，这是刻意的边界。
- `poll` 用 `get_nowait()` + `try/except queue.Empty`，绝不用阻塞的 `get()`。
- 只有拿到结果那一次才不续 `after`，轮询自然结束。

易错点：忘记 `daemon=True`（关窗后线程残留导致进程不退出）；把 `poll` 写成 `while True: q.get()`（把主线程又卡死了）。

---

### 方案 2：Thread + Queue + 消息协议（生产标准）

**适用**：需要进度条、日志输出、多阶段状态、异常上报的真实项目。**这是最推荐的默认方案。**

**消息协议设计**：统一用 `(tag, payload)` 二元组，`tag` 决定主线程怎么处理。

| tag | payload | 主线程动作 |
| --- | --- | --- |
| `progress` | 0–100 的整数 | 更新进度条 |
| `log` | 字符串 | 追加到 Text 日志区 |
| `done` | 结果对象 | 显示结果、恢复按钮 |
| `error` | 异常字符串 | 弹提示、恢复按钮 |

```python
import threading, queue, time, tkinter as tk
from tkinter import ttk, scrolledtext

class App:
    def __init__(self, root):
        self.root = root
        self.q = queue.Queue()
        self.running = False
        self.poll_id = None

        self.btn = ttk.Button(root, text="开始任务", command=self.on_click)
        self.btn.pack(padx=16, pady=8)

        self.var = tk.StringVar(value="等待开始")
        ttk.Label(root, textvariable=self.var).pack(padx=16, anchor="w")

        self.pb = ttk.Progressbar(root, mode="determinate", maximum=100)
        self.pb.pack(fill="x", padx=16, pady=8)

        self.log = scrolledtext.ScrolledText(root, height=8, state="disabled")
        self.log.pack(fill="both", expand=True, padx=16, pady=8)

        self.poll_id = root.after(50, self.poll_queue)

    def on_click(self):
        if self.running:
            return                                  # 防重复点击
        self.running = True
        self.btn.config(state="disabled")
        self.pb["value"] = 0
        self.var.set("任务进行中…")
        threading.Thread(target=self.worker, args=(5,), daemon=True).start()

    def worker(self, seconds):
        """子线程：只 put 消息，绝不碰任何 tkinter 对象"""
        try:
            for i in range(1, 11):
                time.sleep(seconds / 10)            # 模拟分阶段耗时操作
                self.q.put(("progress", i * 10))
                self.q.put(("log", f"阶段 {i}/10 完成"))
            self.q.put(("done", {"rows": 128, "elapsed": seconds}))
        except Exception as e:
            self.q.put(("error", repr(e)))          # 异常也必须回传，否则界面永远转圈

    def poll_queue(self):
        """主线程：唯一更新 UI 的地方"""
        try:
            while True:                             # 一次轮询清空所有积压消息
                tag, data = self.q.get_nowait()
                if tag == "progress":
                    self.pb["value"] = data
                elif tag == "log":
                    self._append_log(data)
                elif tag == "done":
                    self.var.set(f"完成，共 {data['rows']} 行，耗时 {data['elapsed']}s")
                    self._finish()
                elif tag == "error":
                    self.var.set("出错：" + data)
                    self._append_log("[ERROR] " + data)
                    self._finish()
        except queue.Empty:
            pass
        self.poll_id = self.root.after(50, self.poll_queue)

    def _append_log(self, line):
        self.log.config(state="normal")
        self.log.insert("end", line + "\n")
        self.log.see("end")
        self.log.config(state="disabled")

    def _finish(self):
        self.running = False
        self.btn.config(state="normal")

    def shutdown(self):
        if self.poll_id:
            self.root.after_cancel(self.poll_id)    # 销毁前取消轮询，避免 TclError

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 2 · 生产标准")
    root.geometry("460x340")
    app = App(root)
    root.protocol("WM_DELETE_WINDOW", lambda: (app.shutdown(), root.destroy()))
    root.mainloop()
```

逐行要点：

- `while True` + `except queue.Empty` 一次清空队列，避免高频任务下消息积压导致进度显示滞后。
- `worker` 里 `try/except` 包住全部逻辑，异常走 `error` 通道，**否则界面会永远停在「进行中」**。
- 日志区用 `state="disabled"` 防用户编辑，写入时临时改回 `normal`。
- `shutdown()` 里 `after_cancel` 是很多教程漏掉的一步。

易错点：在 `worker` 里 `self.var.set(...)`（跨线程，随机崩）；`poll_queue` 末尾忘了再次 `after`（轮询只跑一次）；`progress` 值超过 `maximum`。

---

### 方案 3：after(0, ...) 从子线程投递（极简写法）

**适用**：几行代码的内部小工具，不想引入 Queue。
**重要**：这个写法有线程安全边界，务必读完警示再用。

```python
import threading, time, tkinter as tk
from tkinter import ttk

def on_click():
    btn.config(state="disabled")
    var.set("处理中…")

    def job():
        time.sleep(2)
        result = "完成：2 秒任务结束"
        root.after(0, finish, result)   # 从子线程把 finish 投递回主线程

    threading.Thread(target=job, daemon=True).start()

def finish(msg):
    var.set(msg)                        # 已在主线程，可以安全改 UI
    btn.config(state="normal")

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 3 · 极简写法")
    root.geometry("300x120")
    var = tk.StringVar(value="等待开始")
    btn = ttk.Button(root, text="开始", command=on_click)
    btn.pack(padx=20, pady=14)
    ttk.Label(root, textvariable=var).pack(padx=20, pady=6)
    root.mainloop()
```

**安全边界（必须知道）**：

`after` 只是往 Tk 的事件队列追加一个定时器事件，所以在**大多数 CPython + 线程版 Tcl 的环境里**从子线程调用能正常工作，这也是它在社区广泛流传的原因。但严格来说，这依然是一次**跨线程的 Tcl 解释器调用**，Python 官方文档并未承诺其线程安全。在部分平台或编译选项下可能抛出：

```
RuntimeError: main thread is not in main loop
```

或出现难以复现的偶发崩溃。

**结论**：

- 自己用的小脚本、一次性工具：可以用，代码最短。
- 要分发给别人、长期运行、或要求稳定的程序：**改用方案 1 / 2 的 Queue 轮询**，那是官方与社区公认最稳的模型。
- 折中做法：子线程只 `q.put(result)`，主线程轮询到后执行 `finish` —— 就是方案 1，只多 5 行代码。

---

### 方案 4：ThreadPoolExecutor + Future（并发与超时）

**适用**：一次发起多个任务、需要返回值、需要超时控制、希望复用线程池而不是每条任务新建线程。

```python
import time, random, tkinter as tk
from tkinter import ttk, scrolledtext
from concurrent.futures import ThreadPoolExecutor, as_completed

def fetch(name, seconds):
    """模块级函数，模拟一个耗时 IO 任务"""
    time.sleep(seconds)
    if name == "任务B":
        raise ValueError("模拟的任务失败")
    return f"{name}: ok ({seconds}s)"

class App:
    def __init__(self, root):
        self.root = root
        self.pool = ThreadPoolExecutor(max_workers=4)
        self.futures = []

        ttk.Button(root, text="并发执行 4 个任务", command=self.on_click).pack(padx=16, pady=8)
        self.var = tk.StringVar(value="等待开始")
        ttk.Label(root, textvariable=self.var).pack(padx=16, anchor="w")
        self.log = scrolledtext.ScrolledText(root, height=9, state="disabled")
        self.log.pack(fill="both", expand=True, padx=16, pady=8)

    def on_click(self):
        self.var.set("执行中…")
        self.futures = [self.pool.submit(fetch, n, random.uniform(0.5, 2.5))
                        for n in ("任务A", "任务B", "任务C", "任务D")]
        for f in self.futures:
            # add_done_callback 在工作线程执行，必须 after(0, ...) 切回主线程
            f.add_done_callback(lambda fut: self.root.after(0, self.on_one_done, fut))
        self.root.after(100, self.watch_all)

    def on_one_done(self, fut):
        """单个任务完成，主线程更新日志"""
        try:
            text = fut.result(timeout=0)       # 已 done，不会阻塞
        except Exception as e:
            text = f"失败: {e}"
        self._append(text)

    def watch_all(self):
        """非阻塞地判断是否全部结束"""
        done = sum(f.done() for f in self.futures)
        self.var.set(f"已完成 {done}/{len(self.futures)}")
        if done < len(self.futures):
            self.root.after(100, self.watch_all)
        else:
            self.var.set("全部结束")

    def _append(self, line):
        self.log.config(state="normal")
        self.log.insert("end", line + "\n")
        self.log.see("end")
        self.log.config(state="disabled")

    def shutdown(self):
        self.pool.shutdown(wait=False, cancel_futures=True)

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 4 · 线程池与 Future")
    root.geometry("420x300")
    app = App(root)
    root.protocol("WM_DELETE_WINDOW", lambda: (app.shutdown(), root.destroy()))
    root.mainloop()
```

逐行要点：

- `add_done_callback` 的 lambda 里只有 `root.after(0, ...)`，**任何 UI 操作都不能写在回调里**。
- `fut.result(timeout=0)` 在 `done()` 为真时立即返回；直接写 `fut.result()` 在异常或竞态下仍有极小阻塞风险，`timeout=0` 更稳。
- `watch_all` 用 `after` 轮询 `done()`，替代了阻塞的 `as_completed()` 和 `wait()`。
- `cancel_futures=True` 需要 Python 3.9+。

易错点：把 `pool.submit(...)` 的返回值直接 `.result()`（阻塞主线程）；`fut.cancel()` 误以为能停掉运行中的任务（只能取消排队中的）。

---

### 方案 5：可复用封装（装饰器与 Worker 类）

**适用**：项目里多个窗口、多个按钮都要防卡，不想每个回调都重复写一遍 Queue + after。

#### 5.1 `@threaded` 装饰器（函数级）

```python
import functools, queue, threading, time, tkinter as tk
from tkinter import ttk

def threaded(fn):
    """把耗时函数变成后台执行；返回 Queue，调用方用 after 轮询结果。

    队列消息格式: ("ok", 返回值) 或 ("err", 异常对象)
    """
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        q = queue.Queue()
        def run():
            try:
                q.put(("ok", fn(*args, **kwargs)))
            except Exception as e:
                q.put(("err", e))
        threading.Thread(target=run, daemon=True).start()
        return q
    return wrapper

def poll_queue(root, q, on_ok, on_err=None, interval=50):
    """通用轮询器：拿到消息后自动停止"""
    try:
        tag, data = q.get_nowait()
    except queue.Empty:
        root.after(interval, poll_queue, root, q, on_ok, on_err, interval)
        return
    if tag == "ok":
        on_ok(data)
    elif on_err:
        on_err(data)

@threaded
def calculate(n):
    time.sleep(2)
    return sum(i * i for i in range(n))

def on_click():
    btn.config(state="disabled")
    var.set("计算中…")
    q = calculate(100000)
    poll_queue(root, q,
               on_ok=lambda v: (var.set(f"结果: {v}"), btn.config(state="normal")),
               on_err=lambda e: (var.set(f"出错: {e}"), btn.config(state="normal")))

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 5.1 · 装饰器")
    root.geometry("300x120")
    var = tk.StringVar(value="等待开始")
    btn = ttk.Button(root, text="计算", command=on_click)
    btn.pack(padx=20, pady=14)
    ttk.Label(root, textvariable=var).pack(padx=20, pady=6)
    root.mainloop()
```

要点：装饰器把「开线程 + 捕异常」完全隐藏，业务函数 `@threaded def calculate(n)` 保持纯净；`poll_queue` 是通用轮询器，任意返回 Queue 的任务都能接。

#### 5.2 `Worker` 类（事件级，支持进度与日志）

```python
import queue, threading, tkinter as tk

class Worker:
    """threading + Queue + after 的通用封装（生产可用）。

    子线程调用 emit(tag, data)；主线程用 on(tag, handler) 注册处理器。
    """
    def __init__(self, root, interval=50):
        self.root = root
        self.interval = interval
        self.q = queue.Queue()
        self.handlers = {}
        self._polling = False
        self._after_id = None

    def on(self, tag, handler):
        self.handlers[tag] = handler
        return self                       # 支持链式: Worker(...).on(...).on(...)

    def emit(self, tag, data=None):
        self.q.put((tag, data))           # 子线程调用，线程安全

    def run(self, fn, *args):
        threading.Thread(target=self._target, args=(fn, args), daemon=True).start()
        self._start_polling()

    def _target(self, fn, args):
        try:
            fn(*args)
        except Exception as e:
            self.q.put(("error", e))

    def _start_polling(self):
        if not self._polling:
            self._polling = True
            self._after_id = self.root.after(self.interval, self._poll)

    def _poll(self):
        try:
            while True:
                tag, data = self.q.get_nowait()
                handler = self.handlers.get(tag)
                if handler:
                    handler(data)         # 主线程执行
        except queue.Empty:
            pass
        self._after_id = self.root.after(self.interval, self._poll)

    def shutdown(self):
        self._polling = False
        if self._after_id:
            self.root.after_cancel(self._after_id)
```

使用示例：

```python
import time, tkinter as tk
from tkinter import ttk

def job(w, total=10):
    for i in range(1, total + 1):
        time.sleep(0.2)
        w.emit("progress", i * 10)
        w.emit("log", f"第 {i} 步完成")
    w.emit("done", "全部完成")

if __name__ == "__main__":
    root = tk.Tk()
    var = tk.StringVar(value="等待开始")
    pb = ttk.Progressbar(root, maximum=100)
    btn = ttk.Button(root, text="开始")
    btn.pack(padx=16, pady=8); pb.pack(fill="x", padx=16, pady=8)
    ttk.Label(root, textvariable=var).pack(padx=16, pady=8)

    w = Worker(root)
    w.on("progress", lambda v: pb.config(value=v))
    w.on("log", lambda s: print("LOG:", s))
    w.on("done", lambda s: (var.set(s), btn.config(state="normal")))
    w.on("error", lambda e: (var.set(f"出错: {e}"), btn.config(state="normal")))
    btn.config(command=lambda: (btn.config(state="disabled"), w.run(job, w)))
    root.mainloop()
```

要点：`Worker` 把「消息协议 + 轮询循环 + 异常兜底 + 取消轮询」全部收进一个类，业务侧只需要 `emit` 和 `on`。第 6 节的完整模板就是这个类的加强版。

---

### 方案 6：asyncio 与 tkinter 桥接

**适用**：项目里已经有 `aiohttp`、`asyncpg`、`websockets` 等 asyncio 生态代码，希望复用而不是改写成同步版本。

**思路**：asyncio 的事件循环不能和 `mainloop()` 抢同一个线程，因此在**独立线程**里 `run_forever()`；GUI 侧用 `loop.call_soon_threadsafe()` 提交协程（线程安全）；结果通过 `Queue` + `after` 回主线程。

```python
import asyncio, queue, threading, tkinter as tk
from tkinter import ttk, scrolledtext

class AsyncBridge:
    def __init__(self, root, on_message, interval=50):
        self.root = root
        self.on_message = on_message
        self.q = queue.Queue()
        self.loop = asyncio.new_event_loop()
        threading.Thread(target=self._run_loop, daemon=True).start()
        root.after(interval, self._poll, interval)

    def _run_loop(self):
        asyncio.set_event_loop(self.loop)
        self.loop.run_forever()

    def submit(self, coro):
        """从 GUI 线程安全地把协程丢进 asyncio 线程"""
        def _create():
            task = self.loop.create_task(coro)
            task.add_done_callback(self._finished)   # 运行在 asyncio 线程
        self.loop.call_soon_threadsafe(_create)

    def _finished(self, task):
        try:
            self.q.put(("done", task.result()))
        except Exception as e:
            self.q.put(("error", repr(e)))

    def _poll(self, interval):
        try:
            while True:
                tag, data = self.q.get_nowait()
                self.on_message(tag, data)           # 主线程
        except queue.Empty:
            pass
        self.root.after(interval, self._poll, interval)

    def shutdown(self):
        self.loop.call_soon_threadsafe(self.loop.stop)

async def fetch_all(names):
    """真实项目里把 asyncio.sleep 换成 aiohttp 请求即可"""
    async def one(name):
        await asyncio.sleep(1)
        return f"{name}: ok"
    return await asyncio.gather(*(one(n) for n in names))

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 6 · asyncio 桥接")
    root.geometry("380x260")
    log = scrolledtext.ScrolledText(root, height=9, state="disabled")
    log.pack(fill="both", expand=True, padx=16, pady=8)

    def show(tag, data):
        log.config(state="normal")
        log.insert("end", f"[{tag}] {data}\n")
        log.see("end")
        log.config(state="disabled")

    bridge = AsyncBridge(root, show)
    ttk.Button(root, text="并发拉取",
               command=lambda: bridge.submit(fetch_all(["A", "B", "C"]))).pack(pady=8)
    root.protocol("WM_DELETE_WINDOW", lambda: (bridge.shutdown(), root.destroy()))
    root.mainloop()
```

要点：

- `call_soon_threadsafe` 是 asyncio 官方提供的**唯一**跨线程提交入口，不要直接 `loop.create_task()`。
- `add_done_callback` 跑在 asyncio 线程里，所以仍然只 `q.put()`，不碰 UI。
- `asyncio.gather` 的并发能力在这个模型里完整保留，界面同时保持流畅。
- 关窗时 `loop.stop()` + daemon 线程，避免进程卡住不退出。

易错点：把 `log.insert()` 写进 `_finished`；在主线程里 `asyncio.run(...)`（阻塞 mainloop）；忘记 `shutdown()` 导致退出时残留线程。

---

### 方案 7：ProcessPoolExecutor（CPU 密集型）

**适用**：纯 Python 大循环、图像处理、加解密、数值计算。这类任务受 GIL 限制，多线程几乎不提速，必须用多进程。

```python
import multiprocessing, tkinter as tk
from tkinter import ttk
from concurrent.futures import ProcessPoolExecutor

def cpu_heavy(n):
    """必须定义在模块顶层且可 pickle；不能是 lambda / 内部函数"""
    return sum(i * i for i in range(n))

class App:
    def __init__(self, root):
        self.root = root
        self.pool = ProcessPoolExecutor(max_workers=2)
        self.future = None

        self.btn = ttk.Button(root, text="执行 CPU 密集计算", command=self.on_click)
        self.btn.pack(padx=16, pady=12)
        self.var = tk.StringVar(value="等待开始")
        ttk.Label(root, textvariable=self.var).pack(padx=16, pady=8)
        self.pb = ttk.Progressbar(root, mode="indeterminate")
        self.pb.pack(fill="x", padx=16, pady=8)

    def on_click(self):
        self.btn.config(state="disabled")
        self.var.set("计算中（子进程执行）…")
        self.pb.start(20)
        self.future = self.pool.submit(cpu_heavy, 20_000_000)
        self.root.after(100, self.watch)          # 轮询 Future，不用 Queue

    def watch(self):
        if not self.future.done():
            self.root.after(100, self.watch)
            return
        self.pb.stop()
        self.btn.config(state="normal")
        try:
            self.var.set(f"结果: {self.future.result(timeout=0)}")
        except Exception as e:
            self.var.set(f"出错: {e}")

    def shutdown(self):
        self.pool.shutdown(wait=False, cancel_futures=True)

if __name__ == "__main__":
    multiprocessing.freeze_support()   # PyInstaller 打包多进程时必需
    root = tk.Tk()
    root.title("方案 7 · 多进程")
    root.geometry("360x160")
    app = App(root)
    root.protocol("WM_DELETE_WINDOW", lambda: (app.shutdown(), root.destroy()))
    root.mainloop()
```

要点：

- `Future` 跨进程可用，**不需要再建 `multiprocessing.Queue`**，`after` 轮询 `done()` 是最简做法。
- 不确定进度时 `ttk.Progressbar(mode="indeterminate")` + `start(20)` 比假进度更诚实。
- Windows 必须有 `if __name__ == "__main__":`；打包成 exe 后必须 `freeze_support()`，否则每开一个任务就弹一个新窗口（子进程递归启动）。
- 传给子进程的参数要可 pickle；大数组用 `multiprocessing.shared_memory` 或写成临时文件，别直接传。

易错点：把 `cpu_heavy` 定义成类方法或内部函数（`AttributeError: Can't pickle local object`）；用普通 `queue.Queue` 在进程间传数据（不会生效）。

---

### 方案 8：取消、超时与优雅退出

**适用**：所有需要「取消」按钮、或关窗时要安全收尾的程序。这是从「能跑」到「能用」的关键一步。

```python
import threading, queue, time, tkinter as tk
from tkinter import ttk, messagebox

class CancellableApp:
    def __init__(self, root):
        self.root = root
        self.q = queue.Queue()
        self.stop_event = threading.Event()
        self.running = False
        self.after_id = None

        frm = ttk.Frame(root); frm.pack(padx=16, pady=10)
        self.start_btn = ttk.Button(frm, text="开始", command=self.start)
        self.start_btn.grid(row=0, column=0, padx=4)
        self.cancel_btn = ttk.Button(frm, text="取消", command=self.cancel, state="disabled")
        self.cancel_btn.grid(row=0, column=1, padx=4)

        self.var = tk.StringVar(value="等待开始")
        ttk.Label(root, textvariable=self.var).pack(padx=16, anchor="w")
        self.pb = ttk.Progressbar(root, mode="determinate", maximum=100)
        self.pb.pack(fill="x", padx=16, pady=10)

    def start(self):
        self.stop_event.clear()
        self.running = True
        self.start_btn.config(state="disabled")
        self.cancel_btn.config(state="normal")
        self.pb["value"] = 0
        self.var.set("运行中…")
        threading.Thread(target=self.worker, daemon=True).start()
        self.after_id = self.root.after(50, self.poll)

    def cancel(self):
        if self.running:
            self.stop_event.set()          # 只发信号，不强杀线程
            self.var.set("正在取消…")
            self.cancel_btn.config(state="disabled")

    def worker(self):
        try:
            for i in range(100):
                if self.stop_event.is_set():
                    self.q.put(("cancelled", None))
                    return
                self.stop_event.wait(0.1)  # 可被中断的等待，替代 time.sleep
                self.q.put(("progress", i + 1))
            self.q.put(("done", "完成"))
        except Exception as e:
            self.q.put(("error", repr(e)))

    def poll(self):
        try:
            while True:
                tag, data = self.q.get_nowait()
                if tag == "progress":
                    self.pb["value"] = data
                else:
                    self.var.set({"done": "完成", "cancelled": "已取消",
                                  "error": "出错: " + str(data)}.get(tag, str(data)))
                    self._finish()
        except queue.Empty:
            pass
        self.after_id = self.root.after(50, self.poll)

    def _finish(self):
        self.running = False
        self.start_btn.config(state="normal")
        self.cancel_btn.config(state="disabled")

    def shutdown(self):
        self.stop_event.set()
        if self.after_id:
            self.root.after_cancel(self.after_id)

    def on_close(self):
        if self.running and not messagebox.askyesno("确认", "任务仍在运行，确定退出？"):
            return
        self.shutdown()
        self.root.destroy()

if __name__ == "__main__":
    root = tk.Tk()
    root.title("方案 8 · 取消与优雅退出")
    root.geometry("340x170")
    app = CancellableApp(root)
    root.protocol("WM_DELETE_WINDOW", app.on_close)
    root.mainloop()
```

要点：

- `threading.Event` 是唯一推荐的取消机制；**不要**用 `ctypes.pythonapi.PyThreadState_SetAsyncExc` 强杀线程，容易造成资源泄漏和状态不一致。
- `stop_event.wait(0.1)` 替代 `time.sleep(0.1)`，取消信号能立刻响应。
- `shutdown()` 里取消 `after` 轮询并 `set()` 停止标志；`messagebox.askyesno` 只在主线程调用。
- 超时控制：线程池方案用 `fut.result(timeout=...)` 配合 `after` 检查；纯线程方案可在 `poll` 里记录开始时间，超时后 `stop_event.set()`。

---

## 4. 方案对比与选型决策

| 方案 | 难度 | 并发能力 | 进度/日志 | 取消 | 线程安全 | 适用任务 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 Thread + Queue | 入门 | 单任务 | 弱 | 需自行加 Event | 最稳 | 一次性结果 |
| **2 消息协议** | 入门+ | 单任务（可扩展） | **强** | 易加 | **最稳** | **默认首选** |
| 3 `after(0)` 投递 | 入门 | 单任务 | 弱 | 需自行加 | 有争议 | 个人小脚本 |
| 4 ThreadPoolExecutor | 中级 | **多任务并发** | 中 | `cancel()` 有限 | 稳 | 批量 IO |
| 5 装饰器 / Worker | 中级 | 视实现 | 强 | 易加 | 稳 | 多窗口复用 |
| 6 asyncio 桥接 | 进阶 | 高并发 IO | 中 | Task.cancel | 稳 | 已有 asyncio 代码 |
| 7 ProcessPoolExecutor | 进阶 | 多核并行 | 弱（用 indeterminate） | 有限 | 稳 | CPU 密集 |
| 8 Event + 协议 | 中级 | 视实现 | 强 | **完整** | 稳 | 需要取消/关窗收尾 |

```mermaid
flowchart TD
    S[耗时任务是什么类型] --> A[IO 密集<br/>网络 文件 数据库]
    S --> B[CPU 密集<br/>纯计算 图像处理]
    S --> C[已有 asyncio 异步代码]
    A --> A1{需要进度或日志吗}
    A1 -->|只要最终结果| A2[方案 1 或 3<br/>小脚本可用 after0]
    A1 -->|需要| A3[方案 2 消息协议]
    A3 --> A4{多个任务并发}
    A4 -->|是| A5[方案 4 线程池]
    A4 -->|多处复用| A6[方案 5 Worker 封装]
    B --> B1[方案 7 ProcessPoolExecutor]
    C --> C1[方案 6 asyncio 桥接]
    A3 --> D[需要取消按钮或关窗确认]
    A5 --> D
    D --> D1[叠加方案 8 Event + WM_DELETE_WINDOW]
```

---

## 5. 常见坑与排查清单

**Q1. 打包后运行闪退，看不到任何报错。**
打包时用了 `--noconsole` / `--windowed`，异常被吞了。调试阶段先用 `--onedir` 且保留控制台，确认没问题再关控制台；或者在 `main()` 外层加 `try/except` 把 traceback 写进日志文件。

**Q2. 报 `RuntimeError: main thread is not in main loop`。**
有代码在子线程里调用了 tkinter 对象。全局搜索 `config(`、`set(`、`insert(`、`messagebox`，确认它们只在 `after` 回调或按钮回调里被调用。

**Q3. 界面不报错但进度条不动 / 标签不刷新。**
通常是子线程里改了 UI 被静默忽略，或 `poll` 末尾忘了再次 `root.after(...)` 导致轮询只跑了一次。在 `poll` 开头打印一次 tag 就能定位。

**Q4. `poll` 里用了 `q.get()`（阻塞版），界面又卡了。**
必须用 `get_nowait()` + `except queue.Empty`。`q.get()` 会把主线程再次堵死。

**Q5. 按钮连点会启动多个任务。**
回调第一行判断 `if self.running: return`，并 `btn.config(state="disabled")`；`_finish()` 里恢复。

**Q6. 任务抛异常后界面永远停在「进行中」。**
`worker` 里必须 `try/except` 包住全部逻辑，并把异常 `put(("error", ...))` 回传，主线程收到后调用 `_finish()` 恢复按钮。

**Q7. 关闭窗口后 Python 进程不退出。**
线程没设 `daemon=True`，或者线程池没 `shutdown(wait=False)`，或者 `after` 轮询没取消。三处都检查。

**Q8. 关窗时报 `TclError: invalid command name`。**
组件销毁后仍有 `after` 回调触发。在 `WM_DELETE_WINDOW` 里 `after_cancel(after_id)` 再 `destroy()`。

**Q9. 进度条更新很卡 / 消息延迟明显。**
轮询间隔太大（如 1000ms）或消息积压。改成 30–50ms，并让 `poll` 用 `while True` 一次清空队列。

**Q10. 开了很多线程但 CPU 密集任务没有变快。**
GIL 限制。改用方案 7 `ProcessPoolExecutor`；IO 密集才适合 `ThreadPoolExecutor`。

**Q11. 想用 `root.update()` 在循环里刷新界面。**
不要。会重入事件循环，用户可在任务中途再次点击导致回调嵌套。改用 `Queue` + `after`。

**Q12. `StringVar.set()` 在子线程里为什么不行？**
它会触发 Tcl 解释器更新所有绑定组件，等价于跨线程调用 Tcl。和直接改组件一样禁止。

**Q13. 一个任务里要弹文件选择框 / 消息框。**
在主线程里先弹（拿到路径/确认），再把结果作为参数传给工作线程。绝不能在子线程里弹。

**Q14. `Future.add_done_callback` 里改 UI 为什么崩？**
回调运行在完成任务的那个工作线程。回调体必须写成 `root.after(0, handler, fut)`。

**Q15. 多进程方案在 Windows 打包后反复启动新窗口。**
缺少 `multiprocessing.freeze_support()` 或 `if __name__ == "__main__":` 保护。

### 排查四步法

1. **保留控制台**（`console=True`）拿到完整 traceback。
2. **在 `worker` 首尾和 `poll` 里打日志**，确认线程确实启动、消息确实 put 出来。
3. **确认所有 UI 调用都在主线程**：给每个改 UI 的函数加一句 `assert threading.current_thread() is threading.main_thread()`，调试期非常有效。
4. **检查收尾**：`daemon`、`shutdown`、`after_cancel` 三件套。

---

## 6. 复制即用：生产级完整模板

把下面整段存成 `app.py`，改掉 `business_logic()` 即可用于新项目。它包含：消息协议、进度条、日志区、防重复点击、取消、异常兜底、关窗确认、轮询取消。

```python
"""Tkinter 多线程防卡死 · 生产级模板 (Python 3.8+)"""
import queue
import threading
import time
import tkinter as tk
from tkinter import ttk, scrolledtext, messagebox


class TaskController:
    """threading + Queue + after 的完整封装。

    消息协议: (tag, payload)
      progress  -> 0..100
      log       -> str
      done      -> 任意结果
      error     -> 异常对象
      cancelled -> None
    """

    def __init__(self, root, interval=50):
        self.root = root
        self.interval = interval
        self.q = queue.Queue()
        self.stop_event = threading.Event()
        self.handlers = {}
        self.running = False
        self.after_id = None
        self._polling = False

    def on(self, tag, handler):
        self.handlers[tag] = handler
        return self

    def emit(self, tag, data=None):
        """子线程调用：只入队，不碰 UI"""
        self.q.put((tag, data))

    def start(self, fn, *args):
        if self.running:
            return False
        self.running = True
        self.stop_event.clear()
        threading.Thread(target=self._target, args=(fn, args), daemon=True).start()
        self._start_polling()
        return True

    def cancel(self):
        if self.running:
            self.stop_event.set()

    def _target(self, fn, args):
        try:
            fn(self, *args)
        except Exception as e:
            self.q.put(("error", e))

    def _start_polling(self):
        if not self._polling:
            self._polling = True
            self.after_id = self.root.after(self.interval, self._poll)

    def _poll(self):
        try:
            while True:
                tag, data = self.q.get_nowait()
                handler = self.handlers.get(tag)
                if handler:
                    handler(data)                       # 主线程执行
                if tag in ("done", "error", "cancelled"):
                    self.running = False
        except queue.Empty:
            pass
        self.after_id = self.root.after(self.interval, self._poll)

    def shutdown(self):
        self.stop_event.set()
        self._polling = False
        if self.after_id:
            try:
                self.root.after_cancel(self.after_id)
            except tk.TclError:
                pass


def business_logic(ctl: TaskController, steps=20):
    """替换成你的真实耗时任务。

    约束：只调用 ctl.emit() 和 ctl.stop_event，绝不碰任何 tkinter 对象。
    """
    for i in range(1, steps + 1):
        if ctl.stop_event.is_set():
            ctl.emit("cancelled")
            return
        ctl.stop_event.wait(0.15)                       # 可被取消的耗时操作
        ctl.emit("progress", int(i / steps * 100))
        ctl.emit("log", f"第 {i}/{steps} 步完成")
    ctl.emit("done", {"rows": steps, "status": "ok"})


class App:
    def __init__(self, root):
        self.root = root
        root.title("Tkinter 多线程模板")
        root.geometry("480x360")

        bar = ttk.Frame(root); bar.pack(fill="x", padx=16, pady=10)
        self.start_btn = ttk.Button(bar, text="开始", command=self.on_start)
        self.start_btn.pack(side="left", padx=4)
        self.cancel_btn = ttk.Button(bar, text="取消", command=self.on_cancel, state="disabled")
        self.cancel_btn.pack(side="left", padx=4)

        self.var = tk.StringVar(value="等待开始")
        ttk.Label(root, textvariable=self.var).pack(fill="x", padx=16)

        self.pb = ttk.Progressbar(root, mode="determinate", maximum=100)
        self.pb.pack(fill="x", padx=16, pady=10)

        self.log = scrolledtext.ScrolledText(root, height=10, state="disabled")
        self.log.pack(fill="both", expand=True, padx=16, pady=8)

        self.ctl = TaskController(root)
        self.ctl.on("progress", lambda v: self.pb.config(value=v))
        self.ctl.on("log", self.append_log)
        self.ctl.on("done", lambda d: (self.var.set(f"完成: {d}"), self.finish()))
        self.ctl.on("error", lambda e: (self.var.set(f"出错: {e}"),
                                        self.append_log(f"[ERROR] {e}"), self.finish()))
        self.ctl.on("cancelled", lambda _: (self.var.set("已取消"),
                                            self.append_log("[INFO] 用户取消"), self.finish()))

    def on_start(self):
        if not self.ctl.start(business_logic, 20):
            return
        self.start_btn.config(state="disabled")
        self.cancel_btn.config(state="normal")
        self.pb["value"] = 0
        self.var.set("运行中…")

    def on_cancel(self):
        self.ctl.cancel()
        self.cancel_btn.config(state="disabled")
        self.var.set("正在取消…")

    def finish(self):
        self.start_btn.config(state="normal")
        self.cancel_btn.config(state="disabled")

    def append_log(self, line):
        self.log.config(state="normal")
        self.log.insert("end", line + "\n")
        self.log.see("end")
        self.log.config(state="disabled")

    def on_close(self):
        if self.ctl.running and not messagebox.askyesno("确认", "任务仍在运行，确定退出？"):
            return
        self.ctl.shutdown()
        self.root.destroy()


if __name__ == "__main__":
    root = tk.Tk()
    app = App(root)
    root.protocol("WM_DELETE_WINDOW", app.on_close)
    root.mainloop()
```

---

## 7. PyInstaller 打包注意事项

多线程 / 多进程程序打包时额外注意这几点：

| 事项 | 说明 |
| --- | --- |
| 调试期保留控制台 | 先 `--onedir` 且不要 `--noconsole`，否则 `ModuleNotFoundError` 和线程异常都看不到，只见闪退 |
| 用对解释器 | 在项目 venv 里执行 `python -m PyInstaller ...`，否则分析的是系统 site-packages，第三方包会漏 |
| 动态导入要补 | `importlib.import_module("pkg." + name)`、`pkgutil.iter_modules()` 这类插件加载，用 `--hidden-import` / `--collect-submodules` / 自定义 hook 补齐 |
| 资源文件路径 | `--onefile` 运行时解压到 `sys._MEIPASS`，基于 `__file__` 的相对路径会失效，用 `getattr(sys, "_MEIPASS", ...)` 包装 |
| 多进程必须加 | Windows 打包 `ProcessPoolExecutor` / `multiprocessing` 时，`if __name__ == "__main__":` 内第一句加 `multiprocessing.freeze_support()`，否则子进程递归启动主窗口 |
| 线程与 daemon | 打包后关窗不退出，多半是线程未设 `daemon=True` 或线程池未 `shutdown` |

示例命令（Windows）：

```bash
venv\Scripts\python -m PyInstaller --onedir --clean --name MyApp app.py --add-data "assets;assets" --hidden-import=pkg.plugin_a
```

---

## 8. 附录：术语与参考

| 术语 | 含义 |
| --- | --- |
| mainloop | tkinter 的主事件循环，运行在主线程，负责分发所有事件与重绘 |
| Tcl/Tk 解释器 | tkinter 底层的解释器对象，与创建它的线程绑定，不保证跨线程安全 |
| GIL | 全局解释器锁，同一时刻只有一个线程执行 Python 字节码，限制 CPU 密集任务的线程并行 |
| daemon 线程 | 主进程退出时被强制终止的后台线程，不适合做需要保证完成的写入操作 |
| Future | `concurrent.futures` 中代表异步任务结果的对象，支持 `done()` / `result()` / `cancel()` |
| 消息协议 | 本文约定的 `(tag, payload)` 二元组格式，用于区分子线程回传的不同类型消息 |
| `_MEIPASS` | PyInstaller onefile 模式运行时解压资源的临时目录 |
| `WM_DELETE_WINDOW` | 窗口管理器发出的「关闭窗口」协议，可用 `root.protocol()` 接管 |

**核心 API 索引**

| API | 用途 | 章节 |
| --- | --- | --- |
| `threading.Thread(..., daemon=True).start()` | 启动工作线程 | 2.1 / 方案 1 |
| `queue.Queue` / `put` / `get_nowait` | 线程安全回传 | 2.2 / 方案 1、2 |
| `root.after(ms, fn, *args)` | 主线程定时轮询 / 跳回主线程 | 2.3 / 全篇 |
| `root.after_cancel(id)` / `after_idle` | 取消定时器 / 空闲时执行 | 2.3 / 方案 2、8 |
| `StringVar` 等变量类 | 主线程内绑定显示 | 2.4 |
| `threading.Event` | 取消信号 | 2.5 / 方案 8 |
| `ThreadPoolExecutor` / `Future` | 并发 IO、结果、超时 | 2.6 / 方案 4 |
| `ProcessPoolExecutor` | CPU 密集并行 | 2.7 / 方案 7 |
| `root.protocol("WM_DELETE_WINDOW", fn)` | 关窗收尾 | 2.8 / 方案 8 |
| `loop.call_soon_threadsafe` | 跨线程提交 asyncio 协程 | 方案 6 |

**记住这一句就够了**：回调只负责启动线程并立刻返回，耗时活全交给工作线程，数据走 `Queue`，UI 只在主线程的 `after()` 回调里改。

---
title: Python GUI 多线程开发参考手册
summary: 从"按钮一点就卡死"讲起，说明阻塞原理、多线程解决思路、六个由浅入深的练习案例，以及可直接套用的生产级模板
tags: [Python, GUI, tkinter, PyQt, 多线程, 并发]
level: 入门 → 进阶
---

# Python GUI 多线程开发参考手册

> 适用场景：按钮里跑了耗时任务（下载、读大文件、调接口、批量计算），窗口变灰、标题栏出现"未响应"。
> 主线示例用 **tkinter**（Python 自带，复制即可运行）；**PyQt5/PySide6** 在第 5 节给出对照写法，思路完全一致。

## 目录

1. [为什么界面会卡死：事件循环与阻塞](#1-为什么界面会卡死事件循环与阻塞)
2. [多线程为什么能解决：三个原则](#2-多线程为什么能解决三个原则)
3. [由浅入深的六个练习](#3-由浅入深的六个练习)
4. [可复用模板](#4-可复用模板)
5. [常见坑与选型速查](#5-常见坑与选型速查)

---

## 1. 为什么界面会卡死：事件循环与阻塞

### 1.1 GUI 程序只有一个"发动机"

所有 GUI 框架（tkinter、PyQt、wxPython、WinForms 同理）内部都是同一个结构：**单线程事件循环**，也叫消息泵。

主线程启动后进入一个死循环，反复做三件事：

```
while True:
    event = 取一个事件()        # 鼠标点击、键盘、重绘请求、定时器…
    if event is None: continue
    派发并执行对应的回调(event)  # 你写的 on_click、on_draw
```

关键点：**你的按钮回调函数，是在这个循环内部被同步调用的。** 回调不返回，循环就转不动。

```python
def on_click(self):
    time.sleep(5)      # 这 5 秒里，事件循环完全停摆
    self.label.config(text="完成")
```

这 5 秒内发生了什么：

| 你以为 | 实际 |
| --- | --- |
| 窗口还在，只是慢 | 主线程卡在 `sleep` 里，一条事件都取不出来 |
| 进度条会动 | 重绘请求（Paint）排在队列里没人处理，界面保持最后一帧 |
| 还能点"取消" | 点击事件只是躺在系统消息队列，等回调返回才被处理 |
| 窗口可以拖动 | Windows 5 秒无响应即判定"未响应"，标题栏变灰白、窗口变"幽灵窗口" |

这就是**界面卡死（freeze / 假死）**：不是程序算得慢，而是**负责画界面和处理输入的那一个线程被占住了**。

### 1.2 三条容易踩的"伪解决方案"

| 做法 | 为什么不行 |
| --- | --- |
| 在循环里 `root.update()` | 手动嵌套跑一次事件循环，会造成事件重入：用户在 `update()` 期间又点了按钮，于是你的回调被递归调用，状态错乱、甚至崩溃。属于用 bug 掩盖 bug |
| 把耗时逻辑写得更快 | 治标。网络慢、文件大、算法复杂度摆在那儿 |
| `thread.join()` 放在按钮回调里 | 等于换了个地方阻塞主线程，卡死时间一点没少 |

### 1.3 多线程解决的问题到底是什么

一句话：**把"耗时"从"事件循环线程"里搬出去，让主线程始终有空转，随时能重绘和响应输入。**

```
主线程（UI 线程）                 工作线程（Worker）
─────────────────                ─────────────────
事件循环持续空转                  执行 sleep / 网络 / 计算
      ↑                                  │
      │   ← 队列 / 信号槽回传结果 ←──────┘
   更新控件
```

注意：**多线程不是让界面变"多线程"，界面永远只由主线程画。** 工作线程负责算，算完把结果交回主线程，主线程再更新控件。

### 1.4 一个必须先记住的红线

**tkinter 不是线程安全的。** 在工作线程里直接 `label.config(...)`、`text.insert(...)`、`messagebox.showinfo(...)`，可能：

- 侥幸正常（最坑，让你以为这样写是对的）；
- 报 `RuntimeError: main thread is not in main loop`；
- 直接段错误崩溃（`Tcl_AsyncDelete: async handler deleted by the wrong thread`）；
- 界面显示错乱、文字串行。

PyQt 同理：控件只能在主线程操作，跨线程必须走信号槽。

---

## 2. 多线程为什么能解决：三个原则

记住这三条，后面所有代码都是它的展开。

1. **主线程只碰 UI。** 事件循环、控件读写、弹窗，全部留在主线程。
2. **工作线程只算数据。** 不 import 任何控件、不调用任何 `.config()` / `.setText()`。
3. **结果必须"回"到主线程。** 两种标准通道：
   - tkinter：`queue.Queue` + `root.after(ms, poll)` 定时轮询（推荐）
   - PyQt：`pyqtSignal` 信号槽（框架原生支持跨线程排队投递）

一句话口诀：**线程干活，队列传话，after 收信。**

---

## 3. 由浅入深的六个练习

> 全部代码可直接运行。建议按顺序敲一遍，每个练习先跑通、再故意改坏（比如把更新控件的代码挪进线程里），观察现象。

### 练习 1（复现问题）：先亲手制造一次卡死

目标：建立"卡死 = 事件循环被占"的直觉。

```python
import time
import tkinter as tk

root = tk.Tk()
root.title("练习1：会卡死的窗口")
root.geometry("320x160")

label = tk.Label(root, text="点按钮试试，然后拖窗口")
label.pack(pady=10)

def on_click():
    label.config(text="开始计算…")
    time.sleep(5)                      # 模拟耗时任务
    label.config(text="计算完成")

tk.Button(root, text="开始（会卡 5 秒）", command=on_click).pack(pady=10)
root.mainloop()
```

观察清单：

- 点击后标题栏变灰、"未响应"；
- 窗口拖不动、点"关闭"没反应；
- "开始计算…"这句话**看不到**——因为重绘请求排在队列里，主线程没空处理。

**这一条最关键：连 `label.config(text="开始计算…")` 都不会显示。** 说明卡住的不是你的计算，是整个界面刷新。

---

### 练习 2（最小可用）：线程 + after 轮询

目标：用最少的代码让界面活过来。理解"工作线程写变量，主线程轮询读变量"。

```python
import threading
import time
import tkinter as tk

class App:
    def __init__(self, root):
        self.root = root
        self.result = None        # 工作线程写、主线程读
        self.running = False

        root.title("练习2：最小多线程")
        root.geometry("320x160")
        self.label = tk.Label(root, text="就绪")
        self.label.pack(pady=10)
        self.btn = tk.Button(root, text="开始", command=self.start)
        self.btn.pack(pady=10)

    def start(self):
        if self.running:
            return
        self.running = True
        self.result = None
        self.btn.config(state="disabled")
        self.label.config(text="计算中…（窗口仍可拖动）")

        threading.Thread(target=self.work, daemon=True).start()
        self.root.after(100, self.check)       # 开始轮询

    def work(self):
        """在工作线程里执行：只算，不碰界面。"""
        time.sleep(3)
        self.result = "计算完成"

    def check(self):
        """在主线程里执行：看结果到没到。"""
        if self.result is not None:
            self.label.config(text=self.result)
            self.btn.config(state="normal")
            self.running = False
        else:
            self.root.after(100, self.check)   # 没到就 100ms 后再看

root = tk.Tk()
App(root)
root.mainloop()
```

三个细节，全部是后面模板的种子：

- `daemon=True`：主窗口关掉时线程跟着退出，不会让进程挂住（代价是任务被强杀，正式项目见模板 1 的收尾处理）。
- `state="disabled"`：任务运行期间禁按钮，避免重复点击开出一堆线程。
- `after(100, self.check)`：**注册**一个 100 毫秒后的回调，立刻返回，不阻塞事件循环。它和 `time.sleep` 的区别就是"挂闹钟"和"睡过去"。

---

### 练习 3（入门）：队列 + 进度条 + 实时日志

目标：多线程真正的价值是**过程中能反馈**，而不只是"算完给个结果"。用 `queue.Queue` 传多段消息。

```python
import queue
import threading
import time
import tkinter as tk
from tkinter import ttk

class App:
    def __init__(self, root):
        self.root = root
        self.q = queue.Queue()

        root.title("练习3：进度与日志")
        root.geometry("420x300")

        self.bar = ttk.Progressbar(root, maximum=100, length=380)
        self.bar.pack(padx=20, pady=12)

        self.btn = tk.Button(root, text="开始下载", command=self.start)
        self.btn.pack(pady=4)

        self.log = tk.Text(root, height=8)
        self.log.pack(padx=20, pady=8, fill="both", expand=True)

        self.root.after(50, self.poll)          # 常驻轮询

    # ---------- 主线程 ----------
    def start(self):
        self.btn.config(state="disabled")
        self.bar["value"] = 0
        self.log.delete("1.0", "end")
        threading.Thread(target=self.worker, daemon=True).start()

    def poll(self):
        try:
            while True:                          # 一次取空，避免积压
                kind, payload = self.q.get_nowait()
                if kind == "progress":
                    self.bar["value"] = payload
                elif kind == "log":
                    self.log.insert("end", payload + "\n")
                    self.log.see("end")
                elif kind == "done":
                    self.log.insert("end", "✅ " + payload + "\n")
                    self.bar["value"] = 100
                    self.btn.config(state="normal")
        except queue.Empty:
            pass
        self.root.after(50, self.poll)

    # ---------- 工作线程 ----------
    def worker(self):
        total = 100
        for i in range(1, total + 1):
            time.sleep(0.05)                     # 模拟分片处理
            self.q.put(("progress", i))
            if i % 20 == 0:
                self.q.put(("log", f"已完成 {i}%"))
        self.q.put(("done", "全部完成"))

root = tk.Tk()
App(root)
root.mainloop()
```

要点：

- 消息统一成 `(类型, 数据)` 二元组，主线程按类型分派——这就是一个极简的"协议"。
- `while True + get_nowait()` 一口气把队列取空，而不是一次只取一条，否则消息积压时界面会"追不上"。
- 轮询常驻（在 `__init__` 里就启动），不要每次点按钮才新建一个轮询，否则会叠出多个轮询循环。

---

### 练习 4（进阶）：可取消 + 异常处理 + 按钮状态

目标：补齐真实项目缺一不可的三件事——**能中途停、出错别崩、状态一致**。

```python
import queue
import threading
import time
import tkinter as tk
from tkinter import ttk, messagebox


class TaskCancelled(Exception):
    pass


class App:
    def __init__(self, root):
        self.root = root
        self.q = queue.Queue()
        self.cancel_event = threading.Event()
        self.worker = None

        root.title("练习4：可取消任务")
        root.geometry("420x260")

        self.bar = ttk.Progressbar(root, maximum=100, length=380)
        self.bar.pack(padx=20, pady=12)

        frame = tk.Frame(root)
        frame.pack()
        self.btn_start = tk.Button(frame, text="开始", command=self.start)
        self.btn_start.pack(side="left", padx=6)
        self.btn_stop = tk.Button(frame, text="取消", command=self.cancel, state="disabled")
        self.btn_stop.pack(side="left", padx=6)

        self.label = tk.Label(root, text="就绪")
        self.label.pack(pady=10)

        self.root.after(50, self.poll)

    # ---------- 主线程 ----------
    def start(self):
        self.cancel_event.clear()
        self.bar["value"] = 0
        self.btn_start.config(state="disabled")
        self.btn_stop.config(state="normal")
        self.label.config(text="运行中…")
        self.worker = threading.Thread(target=self.run_task, daemon=True)
        self.worker.start()

    def cancel(self):
        self.cancel_event.set()          # 只是"举手"，不强制杀线程
        self.btn_stop.config(state="disabled")
        self.label.config(text="正在取消…")

    def poll(self):
        try:
            while True:
                kind, payload = self.q.get_nowait()
                if kind == "progress":
                    self.bar["value"] = payload
                elif kind == "done":
                    self.label.config(text=f"完成：{payload}")
                    self._reset_buttons()
                elif kind == "cancelled":
                    self.label.config(text="已取消")
                    self.bar["value"] = 0
                    self._reset_buttons()
                elif kind == "error":
                    self.label.config(text="出错")
                    self._reset_buttons()
                    messagebox.showerror("任务失败", payload)   # 弹窗必须在主线程
        except queue.Empty:
            pass
        self.root.after(50, self.poll)

    def _reset_buttons(self):
        self.btn_start.config(state="normal")
        self.btn_stop.config(state="disabled")

    # ---------- 工作线程 ----------
    def run_task(self):
        try:
            total = 100
            for i in range(1, total + 1):
                if self.cancel_event.is_set():
                    self.q.put(("cancelled", None))
                    return
                time.sleep(0.05)
                self.q.put(("progress", i))
            self.q.put(("done", f"{total} 项"))
        except Exception as e:                     # 兜底，绝不把异常吞在线程里
            self.q.put(("error", f"{type(e).__name__}: {e}"))

root = tk.Tk()
App(root)
root.mainloop()
```

四个必学点：

1. **取消是"协作式"的。** Python 没有安全的"强杀线程"手段（`thread.terminate` 不存在，ctypes 强杀会泄漏锁和资源）。正确做法是用 `threading.Event` 当旗子，工作线程在每个可中断点检查一次。
2. **异常必须自己接住。** 工作线程里未捕获的异常只会打印到 stderr，界面毫无反应，用户以为程序死了。统一 `try/except` → 打包成 `("error", ...)` 消息回传。
3. **弹窗、改控件只能在主线程**，所以错误信息是"传回去再弹"，不是线程里直接 `messagebox`。
4. **按钮状态与任务生命周期绑定**：开始即禁用、结束/取消/出错恢复，避免重复点击和状态漂移。

---

### 练习 5（对照）：PyQt5 / PySide6 的写法

目标：换成 Qt 后不需要队列了，因为**信号槽天生支持跨线程**（默认为排队连接，自动投递回接收者所在线程）。

```python
import sys
import time
from PyQt5.QtCore import QThread, pyqtSignal
from PyQt5.QtWidgets import (QApplication, QWidget, QVBoxLayout,
                             QPushButton, QProgressBar, QLabel)

# PySide6 用户：把 PyQt5 换成 PySide6，pyqtSignal 换成 Signal 即可


class Worker(QThread):
    progress = pyqtSignal(int)
    succeeded = pyqtSignal(str)       # 不要叫 finished，会覆盖 QThread 自带信号
    failed = pyqtSignal(str)

    def __init__(self, total=100, parent=None):
        super().__init__(parent)
        self.total = total
        self._stop = False

    def stop(self):
        self._stop = True

    def run(self):                    # run 里执行的就是工作线程代码
        try:
            for i in range(1, self.total + 1):
                if self._stop:
                    return
                time.sleep(0.05)
                self.progress.emit(i)         # emit 是线程安全的
            self.succeeded.emit("全部完成")
        except Exception as e:
            self.failed.emit(f"{type(e).__name__}: {e}")


class MainWindow(QWidget):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("练习5：QThread")
        self.resize(420, 200)

        self.bar = QProgressBar()
        self.bar.setMaximum(100)
        self.label = QLabel("就绪")
        self.btn_start = QPushButton("开始")
        self.btn_stop = QPushButton("取消")
        self.btn_stop.setEnabled(False)

        layout = QVBoxLayout(self)
        for w in (self.bar, self.label, self.btn_start, self.btn_stop):
            layout.addWidget(w)

        self.btn_start.clicked.connect(self.start)
        self.btn_stop.clicked.connect(self.cancel)
        self.worker = None

    def start(self):
        self.btn_start.setEnabled(False)
        self.btn_stop.setEnabled(True)
        self.bar.setValue(0)
        self.label.setText("运行中…")

        self.worker = Worker()
        self.worker.progress.connect(self.bar.setValue)     # 自动回到主线程执行
        self.worker.succeeded.connect(self.on_done)
        self.worker.failed.connect(self.on_error)
        self.worker.start()

    def cancel(self):
        if self.worker:
            self.worker.stop()          # 请求停止，注意别 deleteLater，等它自己结束
            self.label.setText("正在取消…")

    def on_done(self, msg):
        self.label.setText(msg)
        self.bar.setValue(100)
        self._reset()

    def on_error(self, msg):
        self.label.setText("出错：" + msg)
        self._reset()

    def _reset(self):
        self.btn_start.setEnabled(True)
        self.btn_stop.setEnabled(False)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    w = MainWindow()
    w.show()
    sys.exit(app.exec_())     # PySide6 / Qt6 用 app.exec()
```

Qt 版要点：

| tkinter | PyQt |
| --- | --- |
| `queue.Queue` + `after` 轮询 | `pyqtSignal.emit()` 自动跨线程投递 |
| 手动检查 `Event` | 同样用一个 bool/Event 协作取消 |
| 主线程改控件 | 槽函数默认在主线程执行，可以直接改控件 |

另有 **`QThreadPool` + `QRunnable`** 写法，适合"一堆小任务"（见模板 4）。`moveToThread` 则是把普通 QObject 搬到线程里的另一种官方范式，本质相同，这里不展开。

---

### 练习 6（进阶认知）：什么时候多线程**救不了**你

目标：搞清 GIL 的边界，避免"加了线程还是卡"。

Python 的 GIL 决定：同一时刻只有一个线程执行字节码。

| 任务类型 | 例子 | 多线程有效吗 |
| --- | --- | --- |
| I/O 密集 | 网络请求、读写文件、数据库、`sleep`、等待用户设备 | ✅ 有效。等待时会释放 GIL |
| CPU 密集 | 大矩阵运算、图像逐像素处理、纯 Python 大循环 | ❌ 基本无效。线程互相抢 GIL，界面仍可能卡 |
| 已有 C 扩展放 GIL | NumPy、Pillow 的多数操作 | ✅ 通常有效（C 层会释放 GIL） |

CPU 密集的正确姿势是**多进程**，界面侧照旧"进度回传"：

```python
import queue, time
import tkinter as tk
from concurrent.futures import ProcessPoolExecutor


def heavy(n):
    """必须是模块级函数，才能被 pickle 到子进程。"""
    total = 0
    for i in range(n):
        total += i * i
    return total


class App:
    def __init__(self, root):
        self.root = root
        self.pending = []                  # 存放还没算完的 Future
        self.pool = ProcessPoolExecutor(max_workers=2)

        self.label = tk.Label(root, text="就绪", width=40)
        self.label.pack(pady=10)
        tk.Button(root, text="开始重计算", command=self.start).pack()

        root.protocol("WM_DELETE_WINDOW", self.on_close)
        self.root.after(100, self.poll)

    def start(self):
        self.label.config(text="计算中…")
        # submit 立即返回 Future，不阻塞主线程
        self.pending.append(self.pool.submit(heavy, 30_000_000))

    def poll(self):
        for fut in list(self.pending):     # 只检查本轮的快照，避免边查边改
            if fut.done():
                self.pending.remove(fut)
                self.label.config(text=f"结果：{fut.result()}")
        self.root.after(100, self.poll)

    def on_close(self):
        self.pool.shutdown(wait=False, cancel_futures=True)
        self.root.destroy()


root = tk.Tk()
App(root)
root.mainloop()
```

（Windows 下多进程要求入口保护：把启动代码放进 `if __name__ == "__main__":`。）

---

## 4. 可复用模板

以下四个模板直接抄进项目改业务函数即可。

### 模板 1：tkinter 通用任务执行器（推荐主力）

特点：任意函数即插即用、支持进度/日志/取消/异常、关窗安全退出。

```python
"""
task_runner.py —— tkinter 后台任务执行器
用法：
    runner = TaskRunner(root)
    runner.submit(my_job, on_done=..., on_error=..., on_progress=...)

    def my_job(ctx):
        for i in range(100):
            if ctx.cancelled:            # 协作式取消
                return
            ...
            ctx.progress(i + 1, "第 %d 步" % (i + 1))
        return "结果对象"
"""
import queue
import threading
import traceback
from dataclasses import dataclass
from typing import Any, Callable, Optional


class TaskCancelled(Exception):
    """工作线程内部用于中断流程的异常。"""


class TaskContext:
    """传给工作函数的上下文：上报进度、查询是否被取消。"""

    def __init__(self, out_queue: "queue.Queue", cancel_event: threading.Event):
        self._q = out_queue
        self._cancel = cancel_event

    def progress(self, value: float, message: str = "") -> None:
        self._q.put(("progress", (value, message)))

    def log(self, message: str) -> None:
        self._q.put(("log", message))

    @property
    def cancelled(self) -> bool:
        return self._cancel.is_set()

    def check_cancel(self) -> None:
        if self._cancel.is_set():
            raise TaskCancelled()


class TaskRunner:
    def __init__(self, root, poll_ms: int = 50, on_idle: Optional[Callable] = None):
        self.root = root
        self.poll_ms = poll_ms
        self.q: "queue.Queue" = queue.Queue()
        self._cancel = threading.Event()
        self._thread: Optional[threading.Thread] = None
        self._callbacks = {}
        self._on_idle = on_idle
        self._alive = True
        self.root.after(self.poll_ms, self._poll)
        self.root.bind("<Destroy>", self._on_destroy, add="+")

    # ---------- 对外接口 ----------
    @property
    def busy(self) -> bool:
        return self._thread is not None and self._thread.is_alive()

    def submit(self, func: Callable[[TaskContext], Any],
               on_done: Optional[Callable[[Any], None]] = None,
               on_error: Optional[Callable[[str], None]] = None,
               on_progress: Optional[Callable[[float, str], None]] = None,
               on_log: Optional[Callable[[str], None]] = None) -> bool:
        if self.busy:
            return False
        self._cancel.clear()
        self._callbacks = dict(on_done=on_done, on_error=on_error,
                               on_progress=on_progress, on_log=on_log)
        self._thread = threading.Thread(target=self._run, args=(func,), daemon=True)
        self._thread.start()
        return True

    def cancel(self) -> None:
        self._cancel.set()

    # ---------- 工作线程 ----------
    def _run(self, func):
        ctx = TaskContext(self.q, self._cancel)
        try:
            result = func(ctx)
            self.q.put(("done", result))
        except TaskCancelled:
            self.q.put(("cancelled", None))
        except Exception:
            self.q.put(("error", traceback.format_exc(limit=3)))

    # ---------- 主线程轮询 ----------
    def _poll(self):
        if not self._alive:
            return
        try:
            while True:
                kind, payload = self.q.get_nowait()
                self._dispatch(kind, payload)
        except queue.Empty:
            pass
        self.root.after(self.poll_ms, self._poll)

    def _dispatch(self, kind, payload):
        cb = self._callbacks
        try:
            if kind == "progress" and cb.get("on_progress"):
                cb["on_progress"](*payload)
            elif kind == "log" and cb.get("on_log"):
                cb["on_log"](payload)
            elif kind == "done":
                if cb.get("on_done"):
                    cb["on_done"](payload)
                elif self._on_idle:
                    self._on_idle()
            elif kind == "error" and cb.get("on_error"):
                cb["on_error"](payload)
            elif kind == "cancelled" and self._on_idle:
                self._on_idle()
        except Exception:
            traceback.print_exc()     # 回调自己的错不要影响轮询

    def _on_destroy(self, event):
        if event.widget is self.root:
            self._alive = False
            self._cancel.set()
```

最小使用示例：

```python
import time
import tkinter as tk
from tkinter import ttk
from task_runner import TaskRunner, TaskContext

root = tk.Tk()
bar = ttk.Progressbar(root, maximum=100, length=360)
bar.pack(padx=20, pady=12)
label = tk.Label(root, text="就绪")
label.pack()
btn = tk.Button(root, text="开始")
btn.pack(pady=8)

runner = TaskRunner(root)


def job(ctx: TaskContext):
    for i in range(1, 101):
        ctx.check_cancel()
        time.sleep(0.05)
        ctx.progress(i, f"{i}%")
    return "100 项全部处理完毕"


def on_progress(value, message):
    bar["value"] = value
    label.config(text=message)


def on_done(result):
    label.config(text=result)
    btn.config(state="normal")


def on_error(err):
    label.config(text="失败，详见控制台")
    print(err)
    btn.config(state="normal")


def start():
    btn.config(state="disabled")
    bar["value"] = 0
    if not runner.submit(job, on_done=on_done, on_error=on_error,
                         on_progress=on_progress):
        label.config(text="已有任务在跑")


btn.config(command=start)
root.mainloop()
```

### 模板 2：装饰器版（单文件小工具用）

适合"这个按钮只干一件事"的简单场景，写法最省。

```python
import functools
import threading
import tkinter as tk
from tkinter import messagebox


def background(root: tk.Tk, on_done=None, on_error=None):
    """把函数丢到工作线程，回调通过 root.after 切回主线程。

    注意：after 是 Tk 调用，理论上也应在主线程发起；
    小工具可接受，严谨项目请用模板 1 的队列方案。
    """
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            def job():
                try:
                    result = func(*args, **kwargs)
                except Exception as e:
                    msg = f"{type(e).__name__}: {e}"
                    if on_error:
                        root.after(0, lambda m=msg: on_error(m))
                    else:
                        root.after(0, lambda m=msg: messagebox.showerror("错误", m))
                    return
                if on_done:
                    root.after(0, lambda r=result: on_done(r))
            threading.Thread(target=job, daemon=True).start()
        return wrapper
    return decorator


# ---- 用法 ----
root = tk.Tk()
label = tk.Label(root, text="就绪", width=30)
label.pack(pady=10)

@background(root, on_done=lambda r: label.config(text=str(r)))
def fetch_data():
    import time
    time.sleep(2)
    return "数据已就绪"

tk.Button(root, text="加载", command=fetch_data).pack(pady=6)
root.mainloop()
```

### 模板 3：线程池版（按钮可能被连点 / 多任务并行）

特点：限定并发数，避免"点十下开十个线程"把机器拖死。

```python
import queue
import tkinter as tk
from concurrent.futures import ThreadPoolExecutor


class PoolRunner:
    """固定大小线程池 + 统一结果队列 + after 轮询。"""

    def __init__(self, root, max_workers: int = 4, poll_ms: int = 50):
        self.root = root
        self.pool = ThreadPoolExecutor(max_workers=max_workers)
        self.q = queue.Queue()
        self._poll_ms = poll_ms
        self._alive = True
        root.after(poll_ms, self._poll)
        root.protocol("WM_DELETE_WINDOW", self.close)

    def submit(self, func, *args, on_done=None, on_error=None, **kwargs):
        future = self.pool.submit(func, *args, **kwargs)
        future.add_done_callback(
            lambda f: self.q.put(("done", (f, on_done, on_error)))
        )
        return future

    def _poll(self):
        if not self._alive:
            return
        try:
            while True:
                _, (future, on_done, on_error) = self.q.get_nowait()
                if future.cancelled():
                    continue
                exc = future.exception()
                if exc is not None:
                    if on_error:
                        on_error(f"{type(exc).__name__}: {exc}")
                elif on_done:
                    on_done(future.result())
        except queue.Empty:
            pass
        self.root.after(self._poll_ms, self._poll)

    def close(self):
        self._alive = False
        self.pool.shutdown(wait=False, cancel_futures=True)
        self.root.destroy()
```

### 模板 4：PyQt 通用 QThread 模板

```python
"""
qt_worker.py —— PyQt5/PySide6 通用后台任务
用法：
    self.task = WorkerTask(my_job)
    self.task.progress.connect(self.on_progress)
    self.task.result.connect(self.on_result)
    self.task.error.connect(self.on_error)
    self.task.start()
"""

from PyQt5.QtCore import QThread, pyqtSignal
# PySide6: from PySide6.QtCore import QThread, Signal as pyqtSignal


class WorkerTask(QThread):
    progress = pyqtSignal(int)        # 0-100
    message = pyqtSignal(str)         # 中间日志
    result = pyqtSignal(object)       # 最终结果
    error = pyqtSignal(str)

    def __init__(self, func, *args, parent=None, **kwargs):
        super().__init__(parent)
        self._func = func
        self._args = args
        self._kwargs = kwargs
        self._stop = False

    def cancel(self):
        self._stop = True

    def is_cancelled(self):
        return self._stop

    def run(self):
        try:
            out = self._func(self, *self._args, **self._kwargs)   # 把 self 当 ctx 用
            if not self._stop:
                self.result.emit(out)
        except Exception as e:
            self.error.emit(f"{type(e).__name__}: {e}")

    # ---- 供业务函数调用的小工具 ----
    def report(self, percent: int, text: str = ""):
        self.progress.emit(percent)
        if text:
            self.message.emit(text)
```

业务函数写法：

```python
import time

def my_job(ctx):
    for i in range(1, 101):
        if ctx.is_cancelled():
            return None
        time.sleep(0.05)
        ctx.report(i, f"处理到 {i}%")
    return "完成"
```

### 模板 5：Qt 线程池版（批量小任务）

```python
from PyQt5.QtCore import QRunnable, QThreadPool, pyqtSignal, QObject


class Signals(QObject):
    done = pyqtSignal(object)
    error = pyqtSignal(str)


class PoolTask(QRunnable):
    def __init__(self, func, *args, **kwargs):
        super().__init__()
        self.func, self.args, self.kwargs = func, args, kwargs
        self.signals = Signals()

    def run(self):
        try:
            self.signals.done.emit(self.func(*self.args, **self.kwargs))
        except Exception as e:
            self.signals.error.emit(f"{type(e).__name__}: {e}")


def submit(pool: QThreadPool, func, *args, on_done=None, on_error=None, **kwargs):
    task = PoolTask(func, *args, **kwargs)
    if on_done:
        task.signals.done.connect(on_done)
    if on_error:
        task.signals.error.connect(on_error)
    pool.start(task)
    return task
```

---

## 5. 常见坑与选型速查

### 5.1 十个高频坑

| # | 坑 | 症状 | 正解 |
| --- | --- | --- | --- |
| 1 | 工作线程里直接改控件 | 偶发崩溃、`main thread is not in main loop` | 消息回主线程再改 |
| 2 | 工作线程里弹 `messagebox` | 卡死或异常 | 回传错误信息，主线程弹 |
| 3 | 忘记 `daemon=True` 或没做退出处理 | 关窗后进程仍驻留 | daemon + 关闭时 `cancel()` |
| 4 | 在 UI 线程 `join()` | 依旧卡死 | 用 `after` 轮询代替等待 |
| 5 | 每次点击都新建轮询 `after` | 刷新越来越快、CPU 飙升 | 轮询只建一次，常驻 |
| 6 | 进度消息一条条塞 | 队列积压、界面延迟 | 只传百分比，或在工作端降频合并 |
| 7 | 进度回调里做重活 | 主线程又被拖慢 | 回调只做"赋值/显示" |
| 8 | 无线程池、狂点按钮 | 线程爆炸 | 按钮禁用 + 线程池限流 |
| 9 | 用 `update()` 顶着 | 事件重入、状态错乱 | 换成线程 + 队列 |
| 10 | CPU 密集也硬上线程 | 还是卡 | 换 `ProcessPoolExecutor` |

### 5.2 选型速查

| 你的情况 | 选择 |
| --- | --- |
| 一个按钮跑一个耗时任务（最常见） | 模板 1 `TaskRunner` |
| 单文件小工具、图省事 | 模板 2 装饰器 |
| 多个任务可能并发、要限流 | 模板 3 `PoolRunner` |
| PyQt 项目、需要进度和结果 | 模板 4 `WorkerTask` |
| PyQt 批量小任务 | 模板 5 `QRunnable` |
| 纯 CPU 密集计算 | `ProcessPoolExecutor` + 队列回传 |
| 任务里有大量 await 型 IO（aiohttp 等） | 独立线程跑 `asyncio.run()`，同样用队列回传结果 |

### 5.3 自检清单（提交代码前过一遍）

- [ ] 按钮回调里没有任何 `sleep` / `join` / 循环等待 / 同步网络请求？
- [ ] 工作线程函数里没有出现任何控件名？
- [ ] 所有异常都被 `try/except` 包住并回传？
- [ ] 任务期间按钮已禁用，结束后恢复？
- [ ] 关闭窗口时线程会被通知停止？
- [ ] 轮询 `after` 只在初始化时注册一次？
- [ ] 任务属于 CPU 密集吗？如果是，是否该换多进程？

---

## 附：一张图记住全部

```
点击按钮
   │
   ├─ 主线程：禁用按钮、显示"处理中"、submit(job) ──→ 立刻返回，事件循环继续转
   │                                                        ↑
   └─ 工作线程：job(ctx)                                    │
        ├─ ctx.progress(30)  ──→ Queue ──→ after 轮询 ──→ 更新进度条
        ├─ ctx.check_cancel() ──→ 用户点了取消就退出
        └─ return 结果        ──→ Queue ──→ 主线程：显示结果、恢复按钮
```
# xlwings 处理 CSV / XLSX / XLSM 文件实战手册

> 从入门到进阶：API 全解、逐方法案例、格式专项与踩坑记录

| 项目 | 内容 |
|---|---|
| 文档版本 | v1.0 |
| 实测环境 | Windows 10/11 · Python 3.13.14 · xlwings 0.37.8 · Microsoft Excel 16.0（中文版） |
| 适用读者 | 需要用 Python 批量处理 Excel / CSV 的开发、数据分析与自动化人员 |
| 文档定位 | 可长期查阅的工具书：每个方法给出参数说明 + 可直接运行的案例 + 实测输出 |

## 目录
- [1　xlwings 概览与选型](#c1)
- [2　核心对象模型：App → Book → Sheet → Range](#c2)
- [3　快速开始：五分钟跑通第一个脚本](#c3)
- [4　连接 Excel 的四种方式与实例隔离](#c4)
- [5　App 对象：进程级控制](#c5)
- [6　Book 工作簿对象：打开、保存、关闭](#c6)
- [7　Sheet 工作表对象：增删、复制、视图与集合](#c7)
- [8　Range 区域对象（上）：定位与读写](#c8)
- [9　Range 区域对象（中）：options 转换详解](#c9)
- [10　Range 区域对象（下）：格式、编辑与数据操作](#c10)
- [11　文件格式专题：.xlsx / .xlsm / .xls / .xlsb](#c11)
- [12　文件格式专题：.csv 的读取、写入与互转](#c12)
- [13　与 pandas / NumPy 协同](#c13)
- [14　进阶：性能优化与批量写入](#c14)
- [15　进阶：VBA 宏调用与 Python 互调](#c15)
- [16　异常处理与排错手册](#c16)
- [17　最佳实践与反模式清单](#c17)
- [附录 A　API 速查表](#c18)
- [附录 B　FileFormat 常量与格式对照](#c19)
- [附录 C　实测结论索引](#c20)

---

<a id="c1"></a>
## 1　xlwings 概览与选型

### 1.1　xlwings 是什么

xlwings 是一个通过 COM 自动化（Windows）或 AppleScript（macOS）驱动本机 Excel 进程的 Python 库。它不直接解析 Office 文件格式，而是“遥控”一个真实的 Excel 程序去打开、读写、保存文件。

这个本质决定了它的能力边界：

- 能做的事最多：公式计算、图表、数据透视表、条件格式、宏调用、打印与导出 PDF，凡是 Excel 能做的都能驱动。
- 必须有 Excel：Windows / macOS 上需要安装正版或已激活的 Microsoft Excel；Linux 服务器无法使用。
- 速度受 COM 往返限制：单个单元格读写很慢，批量读写极快，写法差异可达百倍（见第 14 章实测）。
- 会留下进程：脚本异常退出可能残留隐藏的 EXCEL.EXE 进程，需要规范收尾。

### 1.2　与 openpyxl / pandas 的选型对照

三个库不是替代关系，而是分工关系。按“文件格式 × 任务类型”选择最省事：

| 任务场景 | 推荐方案 | 理由 |
|---|---|---|
| .xlsx 纯读写数据 | openpyxl 或 pandas | 无需 Excel，可在服务器运行，速度快，内存占用可控 |
| .xlsx 需要保留格式 / 图表 / 公式结果 | **xlwings** | openpyxl 会丢失部分图表与公式缓存值；xlwings 由 Excel 本体保存，保真度最高 |
| .xlsm 调用或保留 VBA 宏 | **xlwings** | 只有它能真正运行宏；openpyxl 对 vbaProject.bin 仅能原样携带 |
| .csv 大数据量读取（百万行） | pandas | COM 传输百万行会耗尽内存与时间，pandas 是唯一务实选择 |
| .csv 需要按 Excel 规则解析（日期、千分位、引号） | pandas（`dtype`/`thousands`）或 xlwings | xlwings 走 Excel 解析器，与用户双击打开的结果完全一致 |
| 需要“打开 Excel 让人看着跑” | **xlwings** | 可 `visible=True` 让用户实时看到操作过程，适合演示与人工复核 |
| 定时任务 / 无人值守服务器 | openpyxl / pandas | xlwings 依赖桌面 Excel，服务化部署风险高（无桌面会话时 COM 易失败） |

> **实践建议**　大量数据用 pandas 清洗，成品用 xlwings 落到带格式的模板里；两者通过 DataFrame 交接，是生产环境最稳的组合（第 13 章）。

### 1.3　安装与环境要求

```bash
# 基础安装（Windows 会自动带上 pywin32）
pip install xlwings

# 需要 DataFrame 互转时
pip install xlwings pandas

# 国内网络可用镜像
pip install xlwings pandas -i https://pypi.tuna.tsinghua.edu.cn/simple

# 查看版本，确认装好
python -c "import xlwings; print(xlwings.__version__)"
```

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 7+ / macOS 10.13+（Linux 不支持） |
| Excel | Microsoft Excel 2007 及以上；**WPS 表格不保证兼容 xlwings 的 COM 接口** |
| Python | 3.9 – 3.13（本文实测 3.13.14） |
| 位数 | Python 与 Excel 位数不一致也可工作，但建议同为 64 位 |

> **注意**　本文所有 API 描述与实测结果基于 xlwings 0.37.8。0.26 及更早版本缺少 Range.find、Range.borders、Range.data_validation、Range.conditional_formats、Range.to_png、Sheet.freeze_panes 等新接口，若沿用旧版本请先对照附录 A 的版本标注。

<a id="c2"></a>
## 2　核心对象模型：App → Book → Sheet → Range

xlwings 的对象层级与 Excel 本身一致，记住这张层级关系，后面所有 API 都能对号入座：

| 层级 | 对象 | 获取方式 | 说明 |
|---|---|---|---|
| 第 1 层 | `App` | `xw.App()` / `xw.apps` | 一个 Excel 进程实例，控制可见性、计算模式、警告弹窗 |
| 第 2 层 | `Book` | `app.books.open()` / `app.books.add()` / `xw.Book()` | 一个工作簿文件，管打开、保存、关闭、宏 |
| 第 3 层 | `Sheet` | `book.sheets[0]` / `book.sheets["名"]` | 一张工作表，管增删、复制、视图、表格与图表集合 |
| 第 4 层 | `Range` | `sheet.range("A1")` / `sheet["A1"]` / `sheet.cells(1,1)` | 一个单元格或矩形区域，承载 90% 的读写与格式化操作 |

几条例行的导航关系，用起来非常顺手：

```python
import xlwings as xw

app   = xw.App(visible=False, add_book=False)
book  = app.books.add()
sheet = book.sheets[0]
rng   = sheet.range("A1")

rng.sheet          # 回到工作表
rng.sheet.book     # 回到工作簿
rng.sheet.book.app # 回到 Excel 进程
book.app           # 同上
sheet.book.sheets  # 拿到全部工作表
app.books          # 拿到全部工作簿
xw.apps            # 拿到当前机器上所有 Excel 进程
```

> **记忆法**　越往上越“重”（进程级设置），越往下越“细”（单元格级操作）。性能问题几乎总是因为“在 Range 层做了太多次往返”，而稳定性问题几乎总是因为“在 App 层没做收尾”。

<a id="c3"></a>
## 3　快速开始：五分钟跑通第一个脚本

### 3.1　最小可用示例

下面这段代码实测通过：创建隐藏 Excel 进程 → 新建工作簿 → 写入数据 → 保存为 .xlsx → 关闭并退出。

```python
import xlwings as xw

# 1) 启动一个不可见的 Excel 进程；add_book=False 表示不自动新建工作簿
app = xw.App(visible=False, add_book=False)
app.display_alerts = False      # 关闭弹窗，避免脚本被对话框卡死

try:
    book = app.books.add()      # 新建工作簿
    sheet = book.sheets[0]      # 取第一张表
    sheet.name = "数据"

    sheet.range("A1").value = "产品"
    sheet.range("B1").value = "销量"
    sheet.range("A2:B4").value = [["A", 100], ["B", 250], ["C", 180]]

    book.save(r"D:\out\demo.xlsx")   # 新工作簿调用 save(路径) 即“另存为”
finally:
    book.close()
    app.quit()
```

**运行结果：** 运行结果：生成 demo.xlsx，A1:B4 内容与写入一致，Excel 进程退出无残留。

### 3.2　推荐骨架（with 上下文）

xw.App 实现了上下文管理器，退出代码块时自动 quit()，比手写 try/finally 更省心。实测可用：

```python
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.add()
    book.sheets[0].range("A1").value = "ctx"
    print(book.sheets[0].range("A1").value)   # ctx
# 离开 with 块后，Excel 进程已自动退出
```

> **但要注意**　with xw.App() 只负责退出进程，不负责保存。工作簿若有未保存修改，进程退出时按 display_alerts 与 interactive 的设置可能被静默丢弃。保存动作仍要自己写。

### 3.3　打开已有文件的标准写法

```python
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.open(r"D:\out\demo.xlsx")   # 打开已有文件
    try:
        sheet = book.sheets["数据"]
        print(sheet.range("A1:B4").value)
        sheet.range("C1").value = "备注"
        book.save()                              # 无参保存，写回原文件
    finally:
        book.close()
```

> **为什么不用 xw.Book(路径)**　xw.Book() 在没有运行中的 Excel 时会新建进程，但如果用户已经打开了 Excel，它会附着到那个已有实例上（第 4 章有实测证据）。生产脚本请统一用 app.books.open()，实例可控、互不干扰。

### 3.4　新手最常见的六个错误

| # | 错误写法 | 后果与修正 |
|---|---|---|
| 1 | 逐格循环读写 | 2000 格耗时 5.28 秒；批量写入同样数据仅 0.027 秒（相差约 195 倍）。改为整块赋值。 |
| 2 | 一维列表赋给多行区域 | 数据会**横向铺开**，覆盖右侧列。改用二维列表或 `.options(transpose=True)`。 |
| 3 | `book.save("x.csv")` | 直接抛 `KeyError: '.csv'`。CSV 要用 `book.api.SaveAs()` 或 pandas。 |
| 4 | 不写 `app.quit()` | 隐藏的 EXCEL.EXE 进程不断堆积，最终占满内存或锁住文件。 |
| 5 | 文本数字直接写 | `"00123"` 存入后变成 `123`，前导零丢失。须先设单元格为文本格式。 |
| 6 | 用 UTF-8 无 BOM 的 CSV | Excel 按系统 ANSI 解码，中文全变乱码（实测见 12.3）。 |

<a id="c4"></a>
## 4　连接 Excel 的四种方式与实例隔离

### 4.1　四种方式的差异

| 写法 | 行为 | 适用场景 |
|---|---|---|
| `app = xw.App(...)` 然后 `app.books.open()` | 新建独立 Excel 进程 | **推荐**。批处理、定时任务、需要进程隔离的场合 |
| `xw.Book(路径)` | 有活动实例则**附着**，否则新建 | 交互式探索、Jupyter 里临时代码 |
| `xw.Book()` 无参 | 取当前活动工作簿 | 只想操作用户正在看的表 |
| `xw.books.active` / `app.books.active` | 取活动工作簿对象 | VBA 回调、加载项场景 |

### 4.2　实测：xw.Book() 会附着到用户已打开的 Excel

这是最容易造成“脚本改坏了用户正在编辑的文件”的隐患。实测过程：机器上已有一个可见 Excel 进程（PID 27092）开着某报表，此时执行：

```python
wb4 = xw.Book(r"D:\out\src_book.xlsx")
print(wb4.app)     # <App [excel] 27092>   ← 附着到了用户那个进程
print(len(app.books))  # 0  ← 自己的 app 里一本都没有
```

**运行结果：** 输出：app = ，即用户正在使用的实例；随后对该实例的全局设置（如 calculation）操作会连带影响用户正在编辑的工作簿。

> **结论**　需要“干净的运行环境”时，一律显式创建 app 并用 app.books.open()。只有明确要操作用户当前界面时，才用无参 xw.Book()。

### 4.3　@xw.func / 独立进程：进程级隔离

每个 xw.App() 对应一个独立 EXCEL.EXE（各自有独立 PID），互不影响。要确保彻底隔离：

```python
app = xw.App(visible=False, add_book=False)
print(app.pid)        # 进程号，可配合任务管理器排查残留

# 彻底杀掉该进程（不做保存询问），仅用于异常兜底
app.kill()

# 正常退出（会按设置决定是否提示保存）
app.quit()
```

| 方法 | 区别 |
|---|---|
| `app.quit()` | 正常退出，遵守 `display_alerts`；有未保存修改时可能弹窗或丢弃 |
| `app.kill()` | 强杀进程，**未保存内容全部丢失**，不弹窗。仅在 `quit()` 卡死时兜底 |

<a id="c5"></a>
## 5　App 对象：进程级控制

### 5.1　构造参数

```python
xw.App(visible=None, spec=None, add_book=True, impl=None)
```

| 参数 | 类型 | 说明 |
|---|---|---|
| `visible` | bool | `False` 后台静默运行（推荐）；`True` 让用户看到操作过程。隐藏实例下调用 `sheet.activate()` 会失败（见 7.6）。 |
| `add_book` | bool | 是否自动新建一个空白工作簿。批处理建议 `False`，避免多出一个“工作簿1”。 |
| `spec` | str | 指定 Excel 可执行文件路径，用于多版本 Office 共存时选版本。 |
| `impl` | — | 底层实现对象，一般不用。 |

### 5.2　属性一览

| 属性 | 类型 | 说明与实测 |
|---|---|---|
| `visible` | bool | 是否可见。实测隐藏实例返回 `False` |
| `pid` | int | Excel 进程号，实测 `8092`，可用于排查残留进程 |
| `version` | str | Excel 版本，实测 `"16.0"` |
| `screen_updating` | bool | 关闭屏幕刷新可显著加速大批量写入 |
| `display_alerts` | bool | 默认 `True`。**务必设为 False**，否则“文件已存在是否覆盖”等弹窗会让脚本永久卡住 |
| `interactive` | bool | 是否允许用户交互（键盘鼠标接管） |
| `calculation` | str | `"automatic"` / `"manual"` / `"semiautomatic"`；大批量写公式时设 manual 更快 |
| `cut_copy_mode` | str | 剪切复制模式，跨表粘贴时可能需要 |
| `enable_events` | bool | 是否触发 VBA 事件（写数据时关掉可避免误触发宏） |
| `books` | Books | 该进程内的全部工作簿集合 |
| `api` | COM 对象 | 原生 `Application` 对象，任何未封装能力从这里进入 |
| `selection` | Range | 当前选区 |
| `path` / `startup_path` | str | Excel 程序路径 / 启动目录 |
| `hwnd` | int | 窗口句柄，用于 Windows API 级操作（如置顶窗口） |

### 5.3　方法一览

| 方法 | 说明 |
|---|---|
| `quit()` | 退出 Excel 进程 |
| `kill()` | 强杀进程 |
| `calculate()` | 强制重算所有打开的工作簿 |
| `macro(name)` | 获取全局宏（个人宏工作簿中的宏），返回 `Macro` 可调用对象 |
| `range(cell1, cell2)` | 在**活动工作表**上取区域，等价 `app.selection.sheet.range(...)` |
| `alert(prompt, title, buttons, mode, callback)` | 弹出 Excel 原生对话框（可等待用户输入），用于人工确认节点 |
| `activate(steal_focus)` | 把 Excel 窗口切到前台；隐藏实例调用会报错 |

### 5.4　案例：关闭所有干扰项后批量写入

```python
import xlwings as xw

app = xw.App(visible=False, add_book=False)
try:
    book = app.books.open(r"D:\out\big.xlsx")   # 先开工作簿，再改全局设置
    app.display_alerts = False      # 关弹窗
    app.screen_updating = False     # 关屏幕刷新
    app.calculation = "manual"      # 关自动重算：写公式时提速明显

    sheet = book.sheets[0]
    sheet.range("A1").value = [[i, i * 2] for i in range(1, 5001)]

    app.calculation = "automatic"   # 写完恢复，确保公式结果被计算
    app.screen_updating = True
    book.save()
    book.close()
finally:
    app.quit()
```

> **顺序很关键**　实测发现：在没有任何工作簿打开时设置 app.calculation 会抛错——com_error: 不能设置类 Application 的 Calculation 属性。必须先打开（或新建）工作簿，再设置该属性。

<a id="c6"></a>
## 6　Book 工作簿对象：打开、保存、关闭

### 6.1　打开工作簿 app.books.open()

```python
app.books.open(fullname, update_links=None, read_only=None, format=None,
               password=None, write_res_password=None, ignore_read_only_recommended=None,
               origin=None, delimiter=None, editable=None, notify=None, converter=None,
               add_to_mru=None, local=None, corrupt_load=None)
```

| 参数 | 常用值 | 说明 |
|---|---|---|
| `fullname` | 绝对路径 | **必须用绝对路径**；相对路径会按 Excel 当前目录解析，容易找不到文件 |
| `read_only` | True/False | 只读打开。实测 `api.ReadOnly` 返回 True，可防止误改生产文件 |
| `update_links` | False | 是否更新外部链接。**批处理建议显式 False**，否则打开带外链的文件会卡住等网络 |
| `password` | str | 打开加密工作簿的密码 |
| `format` | str | 分隔符（仅文本文件），如 `","`、`"\t"`，配合 `delimiter` 使用 |
| `ignore_read_only_recommended` | True | 忽略“建议以只读方式打开”的提示 |

### 6.2　属性

| 属性 | 说明与实测 |
|---|---|
| `name` | 文件名（含扩展名）。**执行“另存为”后会跟着变**：实测由 `工作簿1` 变为 `out_macro.xlsm` |
| `fullname` | 完整路径。未保存的新工作簿返回的是文件名（实测 `工作簿1`） |
| `sheet_names` | 全部表名列表，如 `['二月', '三月', '一月']` |
| `sheets` | 工作表集合，支持索引、名称、迭代 |
| `app` | 所属 Excel 进程 |
| `selection` | 当前选区，实测 `$A$1` |
| `api` | 原生 `Workbook` COM 对象，如 `book.api.ReadOnly`、`book.api.SaveAs(...)` |

### 6.3　保存 book.save() 的格式支持与陷阱

```python
book.save(path=None, password=None)
```

- 无参：保存到原路径。对已有文件是“覆盖保存”，对新工作簿会抛错（必须先给路径）。
- 给路径：等价“另存为”，文件格式由扩展名决定。实测保存后 book.name 立即变为新文件名。

xlwings 内部按扩展名映射格式，支持的范围是固定的：

| 扩展名 | FileFormat | 说明 |
|---|---|---|
| .xlsx | xlOpenXMLWorkbook (51) | 默认格式 |
| .xlsm | xlOpenXMLWorkbookMacroEnabled (52) | 宏工作簿，VBA 随文件保存 |
| .xlsb | xlExcel12 (50) | 二进制工作簿，体积小、读写快 |
| .xltx / .xltm | 模板格式 | 普通模板 / 宏模板 |
| .xlam | xlOpenXMLAddIn (55) | 加载项 |
| .xls | xlWorkbookNormal (-4143) | 97-2003 老格式，容量上限 65536 行 |
| .xlt / .xla | 老版模板 / 加载项 | 遗留场景 |
| .html | xlHtml (44) | 导出为网页 |

> **不支持 .csv**　实测 book.save("out.csv") 直接抛 KeyError: '.csv'——映射表里没有 csv 键。CSV 导出必须走 book.api.SaveAs(路径, FileFormat=6) 或 pandas，详见第 12 章。

### 6.4　关闭 book.close()

```python
book.close()          # 关闭，不保存任何未落盘的修改
```

close() 不带保存动作。若工作簿有未保存修改且 display_alerts=True，Excel 可能弹出“是否保存”对话框使脚本阻塞。规范做法是：

```python
book.save()    # 需要保存就先显式保存
book.close()   # 再关闭
```

### 6.5　其他方法与案例

| 方法 | 说明 |
|---|---|
| `activate(steal_focus=False)` | 激活工作簿窗口；隐藏实例下会失败 |
| `macro(name)` | 取得工作簿内宏（`"模块名.宏名"`），返回可调用对象，详见第 15 章 |
| `to_pdf(path, include, exclude, ...)` | 整本导出 PDF。实测生成 49 KB 的正常 PDF |
| `render_template(**data)` | 渲染 Jinja2 模板占位符（`{{name}}`），适合批量生成报表 |
| `sync()` / `flush()` | 仅远程解释器（xlwings Server / Jupyter 远程）场景使用，本地无意义 |
| `json()` | 把工作簿转成 JSON 结构。**实测 Windows 下抛 `NotImplementedError`**，请改用逐表读取 |

#### 案例：把工作簿所有表导出为一份 PDF

```python
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.open(r"D:\out\report.xlsx")
    try:
        # include 可指定表名/索引，exclude 排除某些表
        pdf_path = book.to_pdf(r"D:\out\report.pdf",
                               exclude="Sheet1",
                               quality="standard")
        print("已导出：", pdf_path)
    finally:
        book.close()
```

#### 案例：用模板批量生成报表

```python
# 模板中写占位符： 客户名称：{{ customer }}   金额：{{ amount }}
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    for cust, amt in [("华东公司", 12000), ("华南公司", 9800)]:
        book = app.books.open(r"D:\out\template.xlsx")
        try:
            book.render_template(customer=cust, amount=amt)
            book.save(rf"D:\out\报表_{cust}.xlsx")
        finally:
            book.close()
```

<a id="c7"></a>
## 7　Sheet 工作表对象：增删、复制、视图与集合

### 7.1　获取工作表

```python
sheet = book.sheets[0]            # 按索引（从 0 开始）
sheet = book.sheets["一月"]        # 按名称
sheet = book.sheets.active        # 当前活动表
first, last = book.sheets[0], book.sheets[-1]

for s in book.sheets:             # 迭代
    print(s.name, s.index)
```

> **索引从 0 开始**　但 sheet.index 返回值是 Excel 的 1 基序号。实测三张表 ['二月','三月','一月']，三月.index == 2，而它在 Python 列表中是 [1]。取不存在的表名会抛 KeyError。

### 7.2　新增与复制

```python
book.sheets.add(name=None, before=None, after=None)   # 返回新 Sheet
sheet.copy(before=None, after=None, name=None)        # 复制本表，返回新 Sheet
```

实测行为：

```python
s2 = book.sheets.add("二月")                      # 结果顺序：['二月','三月','一月']
s3 = book.sheets.add(name="三月", before=s1)       # 插到 s1 之前
s4 = s1.copy(before=s2, name="一月副本")            # 连内容一起复制，副本 A1 = 产品
```

> **坑**　不带 before/after 的 add() 不是追加到最后，而是插到当前活动表之前。要让新表排最后，显式写 after=book.sheets[-1]。

### 7.3　删除、移动、重命名

```python
sheet.name = "新名字"      # 重命名
sheet.delete()            # 删除工作表（无确认，数据不可恢复）
sheet.move(before=other, after=None)   # 调整位置
```

### 7.4　清空与视图

| 成员 | 说明与实测 |
|---|---|
| `clear()` | 清内容 + 清格式 |
| `clear_contents()` | 只清内容，保留格式。实测清空后 A1 为 `None` |
| `clear_formats()` | 只清格式，保留内容 |
| `autofit(axis=None)` | 自动列宽/行高。实测长中文文本列宽被自动撑开 |
| `freeze_panes.freeze_at("A2")` | 冻结首行（冻结窗格），`freeze_panes.unfreeze()` 取消 |
| `show_gridlines` | 是否显示网格线 |
| `page_setup` | 页面设置：`orientation`（landscape/portrait）、纸张、边距、打印区域 |
| `visible` | 工作表可见性。**实测隐藏后返回 `0`**（xlSheetHidden），不是 False，判断时用 `if not sheet.visible` |
| `activate()` / `select()` | 激活/选中。**隐藏实例下都会抛异常**，见 7.6 |
| `used_range` | 已用区域；空表实测返回 `$A$1`（不是 None） |
| `cells(row, col)` | 按行列号取单元格，如 `sheet.cells(2, 2)` 即 B2 |

### 7.5　集合对象：表、图表、图片、透视表

| 集合 | 常用方法 | 说明 |
|---|---|---|
| `sheet.tables` | `.add(range, has_headers=True)`、`[name]`、`.count` | Excel 智能表（ListObject），支持结构化引用与自动扩展 |
| `sheet.charts` | `.add(left, top, width, height, chart_type, source)` | 图表，实测可正常设置数据源与类型 |
| `sheet.pictures` | `.add(image, left, top, width, height)` | 插入图片 |
| `sheet.shapes` | `.add_shape(...)` | 任意形状（箭头、矩形、文本框） |
| `sheet.pivot_tables` | `.add(source, ...)` | 数据透视表 |
| `sheet.names` / `book.names` | `.add(name, refers_to)` | 定义名称（命名区域） |

#### 案例：建表、加图表、定义名称

```python
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.add()
    sheet = book.sheets[0]
    sheet.name = "销售"

    sheet.range("A1:B4").value = [["产品", "销量"], ["A", 120], ["B", 260], ["C", 180]]

    # 1) 智能表
    tbl = sheet.tables.add(sheet.range("A1:B4"), has_headers=True)
    tbl.name = "tbl_sales"
    print([t.name for t in sheet.tables])        # ['tbl_sales']
    print(tbl.data_body_range.value)             # [['A',120.0],['B',260.0],['C',180.0]]

    # 2) 图表
    ch = sheet.charts.add(left=260, top=10, width=320, height=220)
    ch.set_source_data(sheet.range("A1:B4"))
    ch.chart_type = "column_clustered"

    # 3) 定义名称
    book.names.add("总销量", "=销售!$B$2:$B$4")
    print(sheet.range("总销量").value)           # [120.0, 260.0, 180.0]

    book.save(r"D:\out\demo_sheet.xlsx")
    book.close()
```

### 7.6　隐藏实例下无法 activate

实测在 App(visible=False) 时执行 sheet.activate() 或 sheet.select()，会抛：

```python
Exception: Could not activate App! Try to instantiate the App with visible=True.
```

但很多操作（例如“只导出某一张表为 CSV”）需要先让目标表成为活动表。绕行方案是绕过 xlwings 的封装，走 COM：

```python
# 隐藏实例下可行（实测通过）
book.api.Sheets("数据").Activate()
print(book.api.ActiveSheet.Name)   # 数据

# 之后再做 SaveAs 等依赖“活动表”的操作
```

> **规律**　凡是 xlwings 封装里带“窗口/焦点”语义的方法（activate、select、app.activate）在隐藏实例下都会失败；api 层的同名 COM 方法通常可以绕过。

<a id="c8"></a>
## 8　Range 区域对象（上）：定位与读写

Range 是 xlwings 中使用频率最高的对象，本文用三章篇幅拆开讲：本章讲怎么定位到区域和怎么读写值；第 9 章讲 options() 的各种转换；第 10 章讲格式编辑与数据操作。

### 8.1　四种取区域的写法

| 写法 | 等价形式 / 说明 |
|---|---|
| `sheet.range("A1")` | A1 记法；`"A1:B10"` 取矩形区域；`"A:A"` 整列；`"1:1"` 整行 |
| `sheet["A1:B10"]` | 语法糖，等价 `sheet.range("A1:B10")` |
| `sheet.cells(行, 列)` | 行列号，从 1 开始；`sheet.cells(2, 3)` 即 C2 |
| `sheet.range((行1,列1), (行2,列2))` | 元组写法，适合循环中动态拼接：`sheet.range((i,1),(i,5))` |

```python
sheet.range("B2").value          # 单格，返回标量
sheet.range("B2:C3").value        # 区域，返回二维列表
sheet["B2:C3"].value              # 同上
sheet.cells(2, 2).address         # '$B$2'
sheet.range((2, 1), (3, 1)).value # A2:A3 的值
sheet.range("A:A").address        # '$A:$A' 整列
sheet.range("1:1").address        # '$1:$1' 整行
```

### 8.2　相对定位：offset / resize / end / expand

| 方法 | 作用（实测结果以 A1:C4 数据为例） |
|---|---|
| `range.offset(行偏移, 列偏移)` | 平移。`A1.offset(1,1)` → `$B$2` |
| `range.resize(行数, 列数)` | 改尺寸，左上角固定。`A1.resize(2,3)` → `$A$1:$C$2` |
| `range.end(方向)` | 按 Ctrl+方向键跳转。`A1.end("right")` → `$C$1`；方向可取 `up/down/left/right` |
| `range.expand(mode)` | 向四周扩展。默认 `"table"`（扩展成连续块）；`"down"/"right"` 只单向扩。`A2.expand()` 在 A2:C4 区域内 → 整行 `['张三','研发',12000.0]` |
| `range.current_region` | 当前连续数据块。`A3.current_region` → `$A$1:$C$4` |
| `sheet.used_range` | 整张表的已用区域；`.last_cell` 取右下角单元格 → `$C$4` |
| `range.entire_column` 等价写法 | 用 `range.column` 拿列号；整列请写 `sheet.range("B:B")` |

> **expand 与 current_region 的区别**　current_region 等于 Ctrl+A 选中的连续块（含表头整块）；expand("table") 从当前格向四周扩展到空行空列边界；expand("down") 等价于从当前格向下选中到空行——处理“一行一条记录”的数据表时最常用。

三种方式获取“数据区右下角”的写法，效果相同但可读性不同：

```python
last_row = sheet.range("A" + str(sheet.cells.last_cell.row)).end("up").row
last_row = sheet.range("A1").end("down").row
last_row = sheet.used_range.last_cell.row
```

### 8.3　读取：value 的返回形态

返回值形态由区域形状决定，与写入时无关：

| 区域 | 返回 | 实测示例 |
|---|---|---|
| 单个单元格 | 标量 | `1.0`（数字一律为 float） |
| 单行 / 单列（n×1 或 1×n） | 一维列表 | `[1.0, 4.0, 7.0]` |
| 矩形区域 | 二维列表（行优先） | `[['张三','研发',12000.0], ...]` |
| 空单元格 | `None` | `[None, 1.0, None]` |
| 公式单元格 | 计算结果值 | `=SUM(C2:C4)` 读出 `29500.0` |
| 错误值（#DIV/0! 等） | `None` | 需 `options(err_to_str=True)` 才拿到 `'#DIV/0!'` |
| 日期 | `datetime.datetime` | `datetime(2026,10,30,14,30)` |

> **数字都是 float**　整数 1 读出来是 1.0。要整数请 options(numbers=int).value；要注意它是截断而非四舍五入（实测 0.123456789 → 0）。

### 8.4　写入：一维列表的方向陷阱（重点）

一维列表默认按“行”写入，与目标区域的形状无关。这是新手最容易造成数据错位的地方：

```python
sheet.range("A2").value = ["张三", "李四", "王五"]
# 实测结果：A2='张三', B2='李四', C2='王五'  ← 横向铺开，而不是纵向
```

三种正确写法：

```python
# 写法 1：二维列表（推荐，最直观）
sheet.range("A2:A4").value = [["张三"], ["李四"], ["王五"]]

# 写法 2：transpose=True
sheet.range("A2").options(transpose=True).value = ["张三", "李四", "王五"]

# 写法 3：行列转置后的二维表整体写入
sheet.range("A2").value = [["张三", 30], ["李四", 25]]   # 2 行 2 列
```

> **真实事故复现**　把 3 个金额写进 C2:C4 时误用一维列表：sheet.range("C2:C4").value = [1200.5, 980, 1050]，结果金额被写进 C2、D2、E2，把右侧“日期”列覆盖掉了（后续读回发现日期变成 980）。改用 .options(transpose=True) 后恢复正常。

### 8.5　写入：支持的数据类型

| Python 类型 | 写入效果 |
|---|---|
| `str` | 文本。**但形如数字的字符串会被 Excel 转成数字**（`"00123"`→`123`） |
| `int` / `float` | 数字 |
| `bool` | TRUE / FALSE |
| `datetime.date/datetime` | 日期/时间（按单元格格式显示） |
| `None` | 空单元格（清空该格） |
| 字符串以 `=` 开头 | **当作公式**写入。要存文本须前置单引号或设文本格式 |
| `list` / `tuple` | 一维横向、二维按行列铺开；长度可小于区域（多余格不动） |
| `numpy.ndarray` | 直接支持。实测 2×2 数组按行列写入；一维数组横向写入 D1:F1 |
| `pandas.DataFrame` | 需配合 `options()`，见第 13 章 |

#### 案例：保住前导零的正确姿势

“订单号 00123”这类需求，必须先设文本格式，再写值。顺序反了无效：

```python
# 错误：先写值，再设格式 —— 值已经是数字 123 了，设格式也救不回来
sheet.range("A2").value = "00123"
sheet.range("A2").number_format = "@"     # 显示为 00123 只是"看起来"，读回仍是 123.0

# 正确：先设文本格式，再写值
sheet.range("A2:A100").number_format = "@"
sheet.range("A2").value = "00123"
print(sheet.range("A2").value)            # '00123'  ← 真的是字符串
```

### 8.6　raw_value 与 value 的区别

```python
sheet.range("J1").formula = "=1+1"
print(sheet.range("J1").value)       # 2.0      ← 计算结果
print(sheet.range("J1").raw_value)   # '=1+1'   ← 原始内容（公式文本）
```

raw_value 在需要“原样搬运”数据（不触发公式重算）时很有用。要读公式文本请用 formula 属性，见 10.1。

<a id="c9"></a>
## 9　Range 区域对象（中）：options 转换详解

options() 是 xlwings 的“数据管道适配器”，返回一个配置好的 Range 代理对象，读写时按配置做转换。它不改变原始单元格内容，只影响本次读写。

```python
rng.options(convert=None, **options)   # 返回新的 Range 代理，可链式 .value
```

### 9.1　全部参数表

| 参数 | 取值 | 作用 | 实测效果 |
|---|---|---|---|
| `convert` | None / dict / list / pd.DataFrame / pd.Series 等 | 目标容器类型 | 配合 `index`、`header` 使用，见第 13 章 |
| `ndim` | 1 / 2 | 强制返回维度 | 单格 `ndim=2` → `[[1.0]]`；单列 `ndim=1` → 一维 |
| `transpose` | True/False | 行列互换 | `A1:B2` 读成 `[[1,4],[2,5]]`；写入时把一维列表变纵向 |
| `expand` | `"table"`/`"down"`/`"right"` | 读取前先扩展区域 | `A1.options(expand="table")` 一次读全表 |
| `numbers` | int / float / str | 数字类型转换 | `numbers=int`：`0.123`→`0`（截断）；`numbers=str`：`123`→`'123.0'` |
| `dates` | datetime / date | 日期类型转换 | `dates=date`：`datetime(2026,10,30,14,30)`→`date(2026,10,30)` |
| `empty` | 任意值 | 空单元格的替代值 | `empty=""`：`[None,1,None]`→`['',1,'']` |
| `err_to_str` | True | 错误值转为字符串 | `#DIV/0!` 由 `None` 变为 `'#DIV/0!'` |
| `format` | 格式字符串 | 按指定格式读取日期/数字 | `format="yyyy-mm-dd"` + `dates=date` |
| `columns` | True / int | 把内层列表视为“一列” | `columns=1` 写入等价于转置 |
| `rows` | True / int | 把内层列表视为“一行”（默认行为） | `rows=1` 与默认一致 |
| `header` | True/False/int | 表头所在行（配合 pandas） | `header=1` 表示首行为列名 |
| `index` | True/False/int | 索引列（配合 pandas） | 写入时常用 `index=False` 去掉行号 |
| `skiprows` / `skipcols` | int | 跳过行/列 | 处理带说明行的报表 |

### 9.2　维度控制案例

```python
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    sheet = app.books.add().sheets[0]
    sheet.range("A1:C3").value = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

    print(sheet.range("A1").value)                     # 1.0
    print(sheet.range("A1").options(ndim=2).value)     # [[1.0]]       单格强制二维
    print(sheet.range("A1:A3").value)                  # [1.0, 4.0, 7.0]  单列即一维
    print(sheet.range("A1:C1").options(transpose=True).value)   # [1.0, 2.0, 3.0]
    print(sheet.range("A1:B2").options(transpose=True).value)   # [[1.0,4.0],[2.0,5.0]]
    sheet.book.close()
```

### 9.3　类型与空值控制案例

```python
sheet.range("I1").value = "00123"          # Excel 会存成数字 123
print(sheet.range("I1").value)                        # 123.0
print(sheet.range("I1").options(numbers=str).value)   # '123.0'  ← 是"数字转字符串"，不是原文

sheet.range("I2").value = 0.123456789
print(sheet.range("I2").options(numbers=int).value)   # 0        ← 截断

sheet.range("I3").formula = "=1/0"
print(sheet.range("I3").value)                          # None
print(sheet.range("I3").options(err_to_str=True).value) # '#DIV/0!'

sheet.range("I5").value = 1
print(sheet.range("I5:I7").value)                      # [None, 1.0, None]
print(sheet.range("I5:I7").options(empty="").value)    # ['', 1.0, '']
```

> **important**　numbers=str 不能帮你保留前导零。"00123" 一旦被 Excel 存成数字，读出来只能是 123，转字符串得到 '123.0'。保零的唯一办法是写入前把单元格设为文本格式（8.5 节）。

### 9.4　日期读取案例

```python
sheet.range("I4").value = datetime.datetime(2026, 10, 30, 14, 30)

print(sheet.range("I4").value)                                  # datetime(2026,10,30,14,30)
print(sheet.range("I4").options(dates=datetime.date).value)     # date(2026,10,30)
print(sheet.range("I4").options(format="yyyy-mm-dd",
                                dates=datetime.date).value)      # date(2026,10,30)
```

> **注意**　numbers=str 对日期无效——实测读日期时仍返回 datetime。要拿日期文本，请先设单元格 number_format 再用 format 参数。

### 9.5　行列表语义：rows 与 columns

```python
data = [[11, 12], [21, 22]]

sheet.range("K1").options(columns=1).value = data   # 每列一组 → 转置写入
# 实测：K1=11, K2=21, L1=12, L2=22

sheet.range("M1").options(rows=1).value = data      # 每行一组（默认行为）
# 实测：M1=11, N1=12, M2=21, N2=22
```

结论：columns=1 是“转置写入”的另一种写法，适合“一组数据一列”的思维习惯；rows=1 与不写等价。

### 9.6　expand 组合读取

```python
# 不知道表有多长时，从 A1 一次读整块
data = sheet.range("A1").options(expand="table", ndim=2).value

# 只向下扩展（每行一条记录，列数已知的场景更快）
col = sheet.range("A2").options(expand="down", ndim=1).value
```

<a id="c10"></a>
## 10　Range 区域对象（下）：格式、编辑与数据操作

### 10.1　公式

| 成员 | 说明 |
|---|---|
| `formula` | 读写公式（英文函数名、逗号分隔）。读单个格返回 str，读区域返回列表 |
| `formula2` | 读写**本地化**公式（如德语 `=SUMME(A1:A2)`、中文分号分隔） |
| `formula_array` | 读写数组公式（Ctrl+Shift+Enter 类） |
| `has_array` | 该区域是否属于数组公式 |

```python
sheet.range("D1").value = "合计"
sheet.range("D2").formula = "=SUM(C2:C4)"
print(sheet.range("D2").formula)   # '=SUM(C2:C4)'
print(sheet.range("D2").value)     # 29500.0     ← 读 value 得到计算结果
```

> **formula2 慎用**　实测在本机（中文版 Excel 16.0）对 formula2 赋值会导致脚本长时间无响应（进程不退出、无报错），只能强杀。生产代码统一用 formula；仅当必须写本地化函数名（德语 SUMME、法语 SOMME 等）时才用 formula2，并加超时保护。

> **批量写格式相同的公式**　用 FORMULATEXT 之外的思路：先在首格写公式，再 range.copy() 到整列，比逐格写公式快得多。

### 10.2　数值格式与字体

| 成员 | 类型 | 说明 |
|---|---|---|
| `number_format` | str | 数字格式串，如 `"#,##0.00"`、`"0.00%"`、`"yyyy-mm-dd"`、`"@"`（文本） |
| `font.bold` / `font.italic` | bool | 加粗 / 斜体 |
| `font.size` | float | 字号（磅） |
| `font.name` | str | 字体名，如 `"微软雅黑"` |
| `font.color` | tuple(r,g,b) | 字色 |
| `font.set(**kwargs)` | — | 一次设置多项：`font.set(bold=True, size=12, color=(255,0,0))` |
| `color` | tuple(r,g,b) | 单元格填充色；`(255,255,255)` 为白 |
| `column_width` / `row_height` | float | 列宽（字符单位）/ 行高（磅） |
| `wrap_text` | bool | 自动换行 |
| `horizontal_alignment` | str | `"left"/"center"/"right"/"general"` |
| `vertical_alignment` | str | `"top"/"center"/"bottom"` |
| `adjust_indent(amount)` | int | 缩进级别 |
| `characters` | — | 单元格内部分字符的格式（富文本），如只把前两个字加粗 |

#### 案例：一份标准的表头 + 数据区排版

```python
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.add()
    sheet = book.sheets[0]

    sheet.range("A1:C1").value = [["产品", "部门", "金额"]]
    sheet.range("A2:C4").value = [["A", "研发", 12000], ["B", "市场", 9000], ["C", "财务", 8500]]

    # 表头
    hdr = sheet.range("A1:C1")
    hdr.color = (68, 114, 196)
    hdr.font.set(bold=True, color=(255, 255, 255), size=11)
    hdr.horizontal_alignment = "center"
    hdr.row_height = 24

    # 数据区
    sheet.range("A2:C4").number_format = "#,##0.00"
    sheet.range("A2:C4").borders.set("all", line_style="continuous",
                                     weight="thin", color=(0, 0, 0))
    sheet.range("C2:C4").horizontal_alignment = "right"

    sheet.autofit()
    book.save(r"D:\out\styled.xlsx")
    book.close()
```

### 10.3　边框

```python
rng.borders.set(which="all", line_style="continuous", weight="thin", color=(0, 0, 0))
rng.borders.clear("everything")
print(rng.borders.line_style)   # 'continuous'
print(rng.borders.weight)       # 'thin'
```

| 参数 | 可选值 |
|---|---|
| `which` | `"all"`、`"top"`、`"bottom"`、`"left"`、`"right"`、`"inside_vertical"`、`"inside_horizontal"`、`"outside"`、`"everything"`；也可传列表 |
| `line_style` | `"continuous"`、`"dash"`、`"dot"`、`"double"`、`"none"` 等 |
| `weight` | `"hairline"`、`"thin"`、`"medium"`、`"thick"` |
| `color` | (r,g,b) 或十六进制串 `"#000000"` |

> **兼容写法**　老代码常用 COM 常量：rng.api.Borders(7).Weight = 2（7=内部横线，9=底部）。两种都可用，新代码建议用 borders.set()，语义清楚。

### 10.4　合并单元格

```python
sheet.range("E1:F1").merge()          # 合并
print(sheet.range("E1").merge_cells)  # True
print(sheet.range("E1").merge_area.address)   # '$E$1:$F$1'

sheet.range("E1:F1").unmerge()        # 取消合并
sheet.range("E1:F1").merge(across=True)   # 按行逐行合并
```

> **写入时机**　合并后只有左上角单元格能存值，向右下写数据会被丢弃。正确顺序是：先 merge()，再给左上角赋值。

### 10.5　数据验证（下拉框）

```python
# 下拉列表
sheet.range("H1:H3").data_validation.set_list(["是", "否"], in_cell_dropdown=True)
print(sheet.range("H1").data_validation.type)   # list

# 整数范围 1~100
sheet.range("H5").data_validation.set_whole_number("between", 1, 100)

# 小数、日期、文本长度、自定义公式
sheet.range("H6").data_validation.set_decimal("greater_than", 0)
sheet.range("H7").data_validation.set_date("between", datetime.date(2026, 1, 1),
                                            datetime.date(2026, 12, 31))
sheet.range("H8").data_validation.set_text_length("less_than_or_equal", 10)
sheet.range("H9").data_validation.set_custom("=LEN(H9)>0")

# 引用另一区域作为来源
sheet.range("J1:J3").value = [["选项1"], ["选项2"], ["选项3"]]
sheet.range("H10").data_validation.set_list(sheet.range("J1:J3"))

# 提示与报错文案
dv = sheet.range("H1").data_validation
dv.input_title = "请选择"
dv.input_message = "只能选是或否"
dv.error_message = "输入不合法"
```

常用操作符（operator）：between、not_between、equal、not_equal、greater_than、greater_than_or_equal、less_than、less_than_or_equal。删除验证用 data_validation.delete()。

### 10.6　条件格式

```python
cf = sheet.range("C2:C4").conditional_formats

# 1) 色阶（白→红）
cf.add_color_scale(["#FFFFFF", "#FF0000"])

# 2) 大于 10000 标红加粗
cf.add_cell_value("greater_than", 10000, fill_color="#FFC7CE",
                  font_color="#9C0006", font_bold=True)

# 3) 数据条
cf.add_data_bar("#638EC6", minimum=0, maximum=15000)

# 4) 图标集
cf.add_icon_set("three_traffic_lights")

# 5) 自定义公式：整行高亮
sheet.range("A2:C10").conditional_formats.add_custom("=$C2>10000", fill_color="#FFF2CC")

print(cf.count)     # 规则数量（属性，不是方法）
cf.clear()          # 清除
```

### 10.7　复制粘贴

| 方法 | 说明 |
|---|---|
| `rng.copy(destination)` | 把本区域复制到目标区域（含格式）。实测可正常搬运数值 |
| `rng.paste(paste, operation, skip_blanks, transpose)` | 粘贴剪贴板内容；`operation="add"` 可做“选择性粘贴-加” |
| `rng.copy_from(source, copy_type, skip_blanks, transpose)` | 从源区域复制到本区域，`copy_type="all"/"values"/"formats"` |
| `rng.copy_picture(appearance, format)` | 把区域复制成图片到剪贴板 |

```python
sheet.range("C1:C6").copy(sheet.range("D1:D6"))          # 值 + 格式一起复制
sheet.range("D1:D6").copy_from(sheet.range("C1:C6"), "values")   # 只复制值
sheet.range("A1:B2").to_png(r"D:\out\range.png")          # 直接存成图片
```

### 10.8　插入与删除

```python
rng.insert(shift="right", copy_origin="format_from_left_or_above")
rng.delete(shift="up")
```

| 参数 | 取值 |
|---|---|
| `shift` | `"right"`（插入后原有内容右移）、`"down"`（下移）；`delete` 时为 `"up"` / `"left"` |
| `copy_origin` | `"format_from_left_or_above"`（默认，沿用旁边格式）、`"format_from_right_or_below"`、`"format_same_as_before"`、`"no_format"` |

```python
sheet.range("A6").value = ["新行A", "新行B"]
sheet.range("A6").insert("down")     # 原 A6 内容下移到 A7
print(sheet.range("A6").value, sheet.range("A7").value)
sheet.range("A7").delete("up")       # 删掉并上移
```

### 10.9　清除的三档力度

| 方法 | 清内容 | 清格式 | 清批注 |
|---|---|---|---|
| `clear_contents()` | ✓ | — | — |
| `clear_formats()` | — | ✓ | — |
| `clear()` | ✓ | ✓ | ✓ |

### 10.10　查找、替换、排序、去重、筛选

| 方法 | 说明 |
|---|---|
| `rng.find(text, whole=False, direction="forward", order="rows", match_case=False)` | 返回第一个匹配的 `Range`，找不到返回 `None`。实测 `find("华南")` → `$B$3` |
| `rng.replace_all(old, new, whole=False, match_case=False)` | 区域内全部替换。实测 `华东`→`华东区` 生效 |
| `rng.sort(keys, ascending=True, has_headers=False)` | 排序。`keys` 为列序号（区域内第几列，从 1 开始），可传列表做多级排序 |
| `rng.remove_duplicates(columns, has_headers=False)` | 去重。`columns` 为判定列序号 |
| `rng.autofilter` | **属性**（不是方法）。返回 `AutoFilter`，可 `apply_values/apply_comparison/apply_top_items/clear` |

```python
# 按第 3 列金额降序
sheet.range("A1:C6").sort(keys=3, ascending=False, has_headers=True)
print([r[2] for r in sheet.range("A2:C6").value])   # [300.0, 250.0, 150.0, 100.0, 80.0]

# 去重（保留首行表头）
sheet.range("E1:E6").remove_duplicates(columns=1, has_headers=True)
print(sheet.range("E1:E6").value)     # ['dup', 1.0, 2.0, 3.0, None, None]

# 筛选：只显示第 2 列等于“华东区”的行
af = sheet.range("A1:C6").autofilter
af.apply_values(field=2, values=["华东区"])
af.clear()      # 取消筛选
```

> **field 的含义**　field 是“区域内第几列”，从 1 开始计数，与 Excel 界面里的列号无关。apply_comparison(field=3, operator="greater_than", value1=200) 做数值比较。

### 10.11　超链接、批注、备注

```python
# 超链接
sheet.range("F3").add_hyperlink("https://www.xlwings.org", "官网", "点击访问")
print(sheet.range("F3").hyperlink)      # 'https://www.xlwings.org/'

# 备注（旧式 Comments → 新版 Notes）
note = sheet.range("A1").add_note("这是备注")
print(note.text, note.author)

# 批注（新版讨论式 Comments，支持回复与已解决状态）
cmt = sheet.range("A1").add_comment("这条需要复核")
cmt.add_reply("已确认，可发布")
cmt.resolve()
```

| 对象 | 主要成员 |
|---|---|
| `Note`（备注） | `text`、`author`、`location`、`delete()` |
| `Comment`（批注） | `text`、`author`、`replies`、`add_reply()`、`resolve()`、`reopen()`、`delete()` |

### 10.12　导出：图片与 PDF

```python
sheet.range("A1:C6").to_png(r"D:\out\range.png")     # 区域截图
sheet.to_pdf(r"D:\out\sheet.pdf")                      # 单表导出
book.to_pdf(r"D:\out\book.pdf", exclude="Sheet1")      # 整本导出，排除某表
print(sheet.to_pdf(r"D:\out\sheet.pdf"))               # 返回生成的绝对路径
```

> **Sheet.to_html 有坑**　实测 sheet.to_html(路径) 在本机中文环境抛 UnicodeDecodeError: 'utf-8' codec can't decode byte ...——它按 UTF-8 读回 Excel 写出的 ANSI 文件。绕行方案：book.api.SaveAs(路径, FileFormat=44) 走 Excel 原生 HTML 导出。

### 10.13　api：兜底通道

凡 xlwings 未封装的能力，都可以通过 .api 拿到底层 COM 对象直接操作。这是 xlwings 相比纯文件解析库的最大优势。

```python
rng.api.Borders(7).Weight = 1            # 内部横线
rng.api.HorizontalAlignment = -4108      # 居中
rng.api.AddComment("旧式批注")
rng.api.NumberFormatLocal = "0.00_ "
rng.api.Validation.Delete()

sheet.api.Rows(1).AutoFit()
sheet.api.PageSetup.Orientation = 2       # 横向
book.api.SaveAs(r"D:\out\x.csv", FileFormat=6)
```

> **使用原则**　先用 xlwings 原生 API，缺失或行为不一致时再用 api。写 api 代码时参数是 COM 常量（数字），需要查 Excel VBA 文档；搜索引擎里查“Excel VBA 常量名”即可拿到位数。

<a id="c11"></a>
## 11　文件格式专题：.xlsx / .xlsm / .xls / .xlsb

xlwings 不直接解析文件，而是交给 Excel 打开，所以格式兼容性完全取决于本机 Excel 版本。下面每种格式都给出「能不能读写」「保存时要注意什么」「实测结论」。

### 11.1　.xlsx（默认格式）

| 操作 | 写法 | 实测 |
|---|---|---|
| 新建并保存 | `book = app.books.add()` → `book.save(路径)` | 成功，生成 8 KB 空工作簿 |
| 打开 | `app.books.open(路径)` | 成功 |
| 覆盖保存 | `book.save()` | 成功，写回原文件 |
| 另存 | `book.save(新路径)` | 成功，`book.name` 随之变化 |

行数/列数上限：1,048,576 行 × 16,384 列。超过请分表或改用数据库。

### 11.2　.xlsm（含宏工作簿）

#### 读取与写入：与 .xlsx 完全一致

```python
book = app.books.open(r"D:\out\报表.xlsm")     # 打开方式没区别
print(book.sheets[0].range("A1").value)
book.sheets[0].range("B2").value = 100
book.save()                                   # 无参保存 → 仍存为 .xlsm，宏保留
book.close()
```

#### 关键规则：保存必须保持 .xlsm 扩展名

| 操作 | 结果 |
|---|---|
| `book.save()`（无参） | **推荐**。按原格式保存，VBA 工程完整保留 |
| `book.save("同名.xlsm")` | 另存为 .xlsm，宏保留 |
| `book.save("xxx.xlsx")` | **危险**：宏会被丢弃。Excel 界面下会弹警告，但脚本里 `display_alerts=False` 时会**静默丢失** |

> **生产警示**　处理用户的 .xlsm 文件时，不要随手 save(路径 + ".xlsx")。宏一旦丢失，用户整套自动化就废了。建议在保存前断言扩展名：
> assert path.lower().endswith(".xlsm"), "宏工作簿必须存为 xlsm"

#### 调用宏

```python
# 工作簿内的宏："模块名.宏名"
book.macro("Module1.MyMacro")()              # 无参调用
book.macro("Module1.CalcByRegion")("华东", 2026)   # 带参调用

# 个人宏工作簿（PERSONAL.XLSB）里的全局宏
app.macro("PERSONAL.XLSB!MyMacro")()
```

VBA 中 Function 定义的宏可以把返回值带回 Python：

```python
# VBA:  Function AddTwo(a As Double, b As Double) As Double
#           AddTwo = a + b
#       End Function
result = book.macro("Module1.AddTwo")(3, 4)
print(result)     # 7.0
```

#### 宏调不通时的两种典型报错（实测原文）

| 报错 | 原因与处置 |
|---|---|
| `com_error: 无法运行"'工作簿1'!Module1.MyMacro"宏。可能是因为该宏在此工作簿中不可用，或者所有的宏都被禁用。` | 宏名写错 / 工作簿里没有这个宏 / 宏被安全策略禁用。检查「文件 → 选项 → 信任中心 → 宏设置」，并确认文件来自受信任位置 |
| `com_error: 不信任到 Visual Basic Project 的程序访问` | 读取 VBA 工程对象（`VBProject`）被拒。需在「信任中心 → 宏设置」勾选**信任对 VBA 工程对象模型的访问**。**注意：运行宏本身不需要这个开关，只有“读写 VBA 代码”才需要** |

> **实测环境说明**　本文机器未开启“信任对 VBA 工程对象模型的访问”，因此无法用脚本自动写入 VBA 代码（这是 Office 的安全默认值，不建议为了脚本去改）。但 调用已有宏不受此限制。book.macro() 返回 Macro 对象是惰性的，只有真正调用时才执行。

#### 把普通工作簿变成宏工作簿

```python
book = app.books.add()
book.sheets[0].range("A1").value = "数据"
book.save(r"D:\out\new_macro.xlsm")     # 得到可存放宏的容器（此时无 VBA 代码）
```

这样生成的文件扩展名是 .xlsm，Excel 打开时不会报警，但里面没有宏。要真正写入 VBA 代码必须在 Excel 里手工编辑，或用上面的“信任 VBA 工程”开关配合 book.api.VBProject。

> **推荐分工**　宏由业务人员在 Excel 里维护，Python 只负责“填数据 → 调宏 → 取结果 → 存档”。这样宏的版本管理交给 Excel，脚本不会因宏内容变化而失效。

### 11.3　.xls（97-2003 老格式）

```python
book = app.books.open(r"D:\out\old.xls")     # 正常打开
book.save(r"D:\out\new.xls")                  # 存回老格式，实测成功（3.4 MB）
book.save(r"D:\out\converted.xlsx")           # 顺便升级为新格式
```

> **老格式限制**　最多 65,536 行 × 256 列；不支持条件格式、部分图表类型。若数据量接近上限，写入会静默截断，务必先检查行数。

### 11.4　.xlsb（二进制工作簿）

```python
book.save(r"D:\out\data.xlsb")     # 实测成功，体积约为 xlsx 的一半
```

适合超大体量数据（几十万行）的存取，读写速度比 .xlsx 快，但只有 Excel 能打开。实测同一份数据：.xls 3.4 MB、.xlsb 1.66 MB。

### 11.5　格式选择速查

| 格式 | 容量 | 支持宏 | 体积 | 建议用途 |
|---|---|---|---|---|
| .xlsx | 104 万行 | 否 | 中 | 通用交付、系统间交换 |
| .xlsm | 104 万行 | **是** | 中 | 带自动化逻辑的业务模板 |
| .xlsb | 104 万行 | 是 | **小** | 大数据量中间存储 |
| .xls | 6.5 万行 | 是 | 大 | 兼容老系统，尽量只读 |
| .csv | 无硬限制 | 否 | 最小 | 纯数据传输，见第 12 章 |

<a id="c12"></a>
## 12　文件格式专题：.csv 的读取、写入与互转

CSV 是 xlwings 最容易踩坑的格式。根因是：CSV 没有格式、没有类型、没有编码声明，所有解释权都在“打开它的程序”手里。Excel 用的规则与 Python 完全不同，这一章把差异逐条实测清楚。

### 12.1　CSV 与 Excel 格式的本质差异

| 维度 | .xlsx / .xlsm | .csv |
|---|---|---|
| 结构 | 多工作表，带完整格式、图表、公式 | **只有一张表**，纯文本行 |
| 类型 | 每格有明确类型 | 无类型，靠打开方推断 |
| 格式 | 颜色、字体、宽度、数字格式全保留 | **全部丢失** |
| 编码 | XML，自带 UTF-8 声明 | 无声明，由系统区域设置决定 |
| 公式 | 保留公式与缓存值 | 只保留计算结果文本 |
| 容量 | 104 万行上限 | 无上限（受内存约束） |

### 12.2　xlwings 打开 CSV 时会发生什么

```python
book = app.books.open(r"D:\out\data.csv")     # 直接打开的后果：
print(book.name)          # 'data.csv'
print(book.sheet_names)   # ['data']      ← 表名 = 文件名去扩展名
print(len(book.sheets))   # 1             ← 永远只有一张表

print(book.sheets[0].range("A1:D4").value)
```

实测得到的三个确定结论：

1. 工作表名自动取文件名（不含扩展名），如 c_utf8bom.csv → 表名 c_utf8bom。
2. 永远只有一张表，无法“多表 CSV”。
3. 数据按 Excel 的本地规则解析：数字变 float、日期变 datetime、引号内逗号正确识别。

### 12.3　编码：三种文件的实测结果（关键）

准备同样的中文内容，分别存成三种编码，用 app.books.open() 打开并读取 A1:D4：

| 文件编码 | 读取结果 | 实测输出 |
|---|---|---|
| UTF-8 **带 BOM** | **正常** | `[['订单号','客户','金额','日期'], [123.0,'张三',1200.5, datetime(...)], ...]` |
| UTF-8 **不带 BOM** | **中文全部乱码** | `[['璁㈠崟鍙?瀹㈡埛', '閲戦', '鏃ユ湡', None], ...]` |
| GBK / ANSI | **正常** | `[['订单号','客户','金额','日期'], ...]` |

> **根因**　中文版 Excel 用系统 ANSI（GBK/GB18030）解码无 BOM 的 CSV。UTF-8 字节被当 GBK 解释，于是出现“璁㈠崟鍙”这类典型乱码；更糟的是某些字节组合会被吃成 ?，导致列都错位（实测表头从 4 列变 3 列 + None）。

> **结论**　给 Excel 看的 CSV，要么存成 UTF-8 with BOM（encoding="utf-8-sig"），要么存成 GBK。绝对不要用裸 UTF-8。

### 12.4　类型推断：CSV 打开后值会“变样”

同一份 CSV，字段内容与 Excel 读回的结果对照：

| CSV 原文 | 读回值 | 说明 |
|---|---|---|
| `00123` | `123.0` | **前导零被吃掉**，且变成浮点 |
| `1200.50` | `1200.5` | 精度保留，末尾零丢失 |
| `2026-01-05` | `datetime.datetime(2026,1,5,0,0)` | 自动识别为日期 |
| `"王五, 赵六"` | `'王五, 赵六'` | 引号正确剥离，内部逗号不拆列 |
| `"1,050.00"` | `1050.0` | 引号内千分位被识别为数字 |

> **业务影响**　订单号、身份证号、手机号、工号这类“像数字的编号”，用 xlwings 直接打开 CSV 一定会丢零。要么改用 pandas（dtype=str），要么接受丢零后无法回写。

### 12.5　写 CSV：book.save() 不支持

```python
book.save(r"D:\out\data.csv")
# KeyError: '.csv'      ← 实测报错，xlwings 的保存映射表里没有 csv
```

正确姿势是走 Excel 原生的 SaveAs：

```python
book.api.SaveAs(r"D:\out\data.csv", FileFormat=6)
```

| FileFormat | 含义 | 实测结果 |
|---|---|---|
| `6` | xlCSV（ANSI） | **可用**。中文按 GBK 写出，Excel/WPS 双击正常；Python 需用 `gbk` 读 |
| `62` | xlCSVUTF8（CSV UTF-8） | **本机报错**：`类 Workbook 的 SaveAs 方法无效`。该格式码在部分 Office 版本/语言包下不可用 |
| `42` | xlUnicodeText（制表符分隔） | 可用，写出 UTF-16LE 文本 |

> **三个必知限制**　1）只导出活动表——多表工作簿导 CSV 只得到当前活动的那一张；
> 2）无法指定编码——FileFormat=6 由系统区域决定（中文环境=GBK）；
> 3）格式全丢——颜色、列宽、数字格式不会带过去，但文本格式的 00123 会原样写成 00123（实测保留）。

#### 如何指定“导出哪张表”

因为只导活动表，必须先切换活动表。隐藏实例下 sheet.activate() 会失败（7.6 节），要用 COM：

```python
book.api.Sheets("数据").Activate()      # 隐藏实例下也可用（实测）
book.api.SaveAs(r"D:\out\data.csv", FileFormat=6)
```

### 12.6　三种 CSV 方案对比

| 方案 | 适用场景 | 优点 | 缺点 |
|---|---|---|---|
| **A. 纯 pandas** `read_csv` / `to_csv` | 纯数据转换、大数据量、服务器端 | 编码可控、类型可控、速度快、无 Excel 依赖 | 不涉及任何 Excel 格式能力 |
| **B. pandas 读 + xlwings 写 xlsx** | CSV → 带格式报表（最常用） | 读得准（可全按字符串）+ 写到模板保真 | 需要两步，代码略长 |
| **C. xlwings 原生** `books.open` / `SaveAs` | 要与“用户双击打开”的结果完全一致 | 完全复刻 Excel 解析规则 | 丢零、日期自动转换、编码不可控 |

### 12.7　方案 B 完整配方（已实测通过）

需求：把一份可能带 BOM、可能带千分位、订单号必须保零的 CSV，转成排版好的 xlsx。

```python
import pandas as pd
import xlwings as xw

def read_csv_smart(path, **kwargs):
    """自动尝试 UTF-8-BOM 与 GB18030，读不出再报错。"""
    for enc in ("utf-8-sig", "gb18030"):
        try:
            return pd.read_csv(path, encoding=enc, **kwargs)
        except UnicodeDecodeError:
            continue
    raise ValueError(f"无法识别编码：{path}")

def csv_to_xlsx(csv_path, xlsx_path, text_cols=("订单号",), num_cols=("金额",)):
    # 1) 全部按字符串读，先不做任何类型推断，避免丢零
    df = read_csv_smart(csv_path, dtype=str, keep_default_na=False)

    app = xw.App(visible=False, add_book=False)
    app.display_alerts = False
    try:
        book = app.books.add()
        sheet = book.sheets[0]
        sheet.name = "数据"

        rows, cols = df.shape
        block = sheet.range((1, 1), (rows + 1, cols))

        # 2) 先把整块设为文本格式，再写值 —— 顺序不能反
        block.number_format = "@"
        block.value = [df.columns.tolist()] + df.values.tolist()

        # 3) 数值列单独还原成数字（顺便清洗千分位）
        for name in num_cols:
            if name not in df.columns:
                continue
            idx = list(df.columns).index(name) + 1
            col = sheet.range((2, idx), (rows + 1, idx))
            values = df[name].str.replace(",", "", regex=False).astype(float)
            col.number_format = "#,##0.00"
            col.options(transpose=True).value = values.tolist()

        # 4) 表头美化
        hdr = sheet.range((1, 1), (1, cols))
        hdr.color = (68, 114, 196)
        hdr.font.set(bold=True, color=(255, 255, 255))
        hdr.horizontal_alignment = "center"
        sheet.autofit()

        book.save(xlsx_path)
        book.close()
        return xlsx_path
    finally:
        app.quit()

if __name__ == "__main__":
    csv_to_xlsx(r"D:\out\data.csv", r"D:\out\data.xlsx")
```

#### 实测输出

```text
写回后 A2 = '00123'          ← 前导零保住了（字符串）
金额列   = [1200.5, 980.0, 1050.0]   ← 千分位已清洗为数字
整表回读 = [['订单号','客户','金额','日期'],
            ['00123','张三', 1200.5, '2026-01-05'],
            ['00124','李四',  980.0, '2026-01-06']]
```

> **配方里的两个关键点**　一是 block.number_format = "@" 必须在 block.value = ... 之前；
> 二是数值列回写要用 .options(transpose=True)，否则一维列表会横向铺开覆盖相邻列（8.4 节真实事故）。

### 12.8　方案 A：pandas 直读直写（最稳的传输通道）

```python
import pandas as pd

# 读：指定编码、全字符串、禁用 NA 推断
df = pd.read_csv(r"D:\in\data.csv",
                 encoding="utf-8-sig",     # 或 gb18030
                 dtype=str,                # 全部当字符串，保住前导零
                 keep_default_na=False,    # 空值保持 ''，不转 NaN
                 sep=",",                  # 分隔符，制表符写 "\t"
                 thousands=",",            # 若要让 pandas 处理千分位
                 skiprows=0,
                 nrows=None)

# 写：给 Excel 看就带 BOM；给系统对接就用纯 UTF-8
df.to_csv(r"D:\out\clean.csv", index=False, encoding="utf-8-sig")

# 大文件分块处理，避免内存爆掉
for chunk in pd.read_csv(r"D:\in\big.csv", chunksize=100_000, dtype=str):
    process(chunk)
```

| 参数 | 什么时候必须写 |
|---|---|
| `encoding="utf-8-sig"` | 文件可能来自 Excel（带 BOM）；不写会在首列名里多出一个 `\ufeff` |
| `dtype=str` | 有编号类字段（订单号、身份证、工号）时必写 |
| `keep_default_na=False` | 希望空值是空字符串而不是 `NaN` |
| `thousands=","` | 数值列含千分位逗号 |
| `chunksize` | 文件超过内存的 1/3 |

### 12.9　CSV 与 Excel 互转速查

| 转换 | 推荐写法 |
|---|---|
| CSV → XLSX | 方案 B（12.7）：pandas 读 + xlwings 写，保零且可排版 |
| CSV → XLSX（只要数据） | `df.to_excel(路径, index=False)` 最省事（openpyxl 引擎） |
| XLSX → CSV（要 Excel 兼容） | `book.api.SaveAs(路径, FileFormat=6)`，先激活目标表 |
| XLSX → CSV（要 UTF-8） | `sheet.range("A1").options(expand="table", ndim=2).value` 取值后 `df.to_csv(encoding="utf-8-sig")` |
| CSV → XLSM（套宏模板） | 打开 .xlsm 模板 → 写入数据 → `book.save(新.xlsm)` 或调宏后保存 |
| 多表 → 单个 CSV | 逐表导出为多个 CSV，或先合并成一张表再导出（CSV 不支持多表） |

#### 案例：XLSX 某表转 UTF-8 CSV（不依赖 SaveAs）

```python
import pandas as pd
import xlwings as xw

with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.open(r"D:\out\report.xlsx")
    try:
        sheet = book.sheets["数据"]
        data = sheet.range("A1").options(expand="table", ndim=2).value
        df = pd.DataFrame(data[1:], columns=data[0])
        df.to_csv(r"D:\out\report.csv", index=False, encoding="utf-8-sig")
        print(df.head())
    finally:
        book.close()
```

<a id="c13"></a>
## 13　与 pandas / NumPy 协同

### 13.1　写 DataFrame 到工作表

```python
import pandas as pd, xlwings as xw

df = pd.DataFrame({"订单号": ["00123", "00124"],
                   "客户": ["张三", "李四"],
                   "金额": [1200.5, 980.0],
                   "日期": pd.to_datetime(["2026-01-05", "2026-01-06"])})

sheet.range("A1").options(index=False).value = df
```

| options | 效果 |
|---|---|
| `index=False` | 不写行号列（**最常用**，否则左边会多一列 0,1,2…） |
| `index=True` / 默认 | 把索引写到第一列 |
| `header=False` | 不写列名，只写数据 |
| `index=False, header=False` | 纯数据块（贴到已有表头下方时用） |

> **DataFrame 的 dtype 管不住 Excel**　即使 df["订单号"] 是 object/str 类型，写进单元格后 Excel 仍会把 "00123" 存成数字 123（实测读回 123.0）。保零必须在写入前设 number_format="@"。

### 13.2　从工作表读成 DataFrame

```python
# 带表头读取（最常用）
df = sheet.range("A1").options(pd.DataFrame, index=False, expand="table").value

# 指定区域 + 指定表头所在行
df = sheet.range("A1:D4").options(pd.DataFrame, header=1, index=False).value

# 读成 Series
ser = sheet.range("C2:C4").options(pd.Series, index=False).value
```

实测输出（注意 dtype 由 Excel 中的实际内容决定）：

```text
      订单号  客户      金额         日期
0  123.0  张三  1200.5 2026-01-05
1  124.0  李四   980.0 2026-01-06
dtypes: {'订单号': 'float64', '客户': 'str', '金额': 'float64', '日期': 'datetime64[us]'}
```

> **取巧写法**　不想记 options 参数时，直接用 value 拿二维列表再手工转：pd.DataFrame(data[1:], columns=data[0])。可读性更好，也不容易漏 index=False。

### 13.3　NumPy 数组

```python
import numpy as np

sheet.range("A1").value = np.array([[1.5, 2.5], [3.5, 4.5]])   # 按行列写入
sheet.range("D1").value = np.array([10, 20, 30])                # 一维→横向写入 D1:F1
print(sheet.range("D1:F1").value)                               # [10.0, 20.0, 30.0]
```

大数组直接赋值是性能最高的写法之一：实测 20000 行 × 8 列写入 0.74 秒、读回 0.12 秒。

### 13.4　协同分工建议

| 环节 | 工具 | 说明 |
|---|---|---|
| 读取原始数据 | pandas / openpyxl | 快、可控、不依赖 Excel |
| 清洗与计算 | pandas / NumPy | 向量化运算比逐格判断快几个数量级 |
| 写入成品报表 | xlwings | 套模板、保格式、加图表、调宏 |
| 导出交付 | xlwings（PDF/CSV）或 pandas（CSV） | PDF 只能靠 xlwings |

<a id="c14"></a>
## 14　进阶：性能优化与批量写入

### 14.1　实测数据

同一台机器（Windows / Excel 16.0 / xlwings 0.37.8），同样写入 2000 个单元格：

| 写法 | 耗时 | 相对倍数 |
|---|---|---|
| 逐格循环 `for r in range(1, 2001): range((r,1)).value = r` | **5.28 秒** | 1× |
| 整块赋值 `range("C1").value = [[i] for i in ...]` | **0.027 秒** | **≈195×** |

| 大批量场景 | 实测 |
|---|---|
| 20000 行 × 8 列 NumPy 写入 | 0.74 秒 |
| 20000 行 × 8 列读回 | 0.12 秒 |

> **为什么差这么多**　每次 .value 都是一次跨进程 COM 调用（Python → Excel）。批量赋值把 N 次往返压缩成 1 次，所以差距是数量级的，不是常数倍。

### 14.2　优化清单（按收益排序）

1. 整块读写，永不逐格。一次 range("A1:Z10000").value 胜过一万次单格操作。
2. 关屏幕刷新：app.screen_updating = False。
3. 关自动重算：写公式前 app.calculation = "manual"，写完改回 "automatic"。记得先开工作簿
4. 关弹窗：app.display_alerts = False，避免任何模态对话框。
5. 用数组/列表而非 DataFrame 逐行写。DataFrame 先 .values.tolist() 再赋值更快。
6. 减少工作表切换。activate() 是昂贵操作，且隐藏实例下不可用。
7. 能算在 Python 里就别写公式。Excel 重算 10 万行公式远慢于 pandas。
8. .xlsb 加速：大数据量中间落盘用 .xlsb 比 .xlsx 快且小。

### 14.3　模板：高性能 ETL 骨架

```python
import time
import xlwings as xw

def export(df, template_path, out_path):
    t0 = time.perf_counter()

    app = xw.App(visible=False, add_book=False)
    app.display_alerts = False
    try:
        book = app.books.open(template_path)
        app.screen_updating = False          # 必须在有工作簿之后
        app.calculation = "manual"

        sheet = book.sheets["数据"]
        rows, cols = df.shape

        # 一次性写整块
        sheet.range((2, 1), (rows + 1, cols)).value = df.values.tolist()

        app.calculation = "automatic"
        app.screen_updating = True
        book.save(out_path)
        book.close()
    finally:
        app.quit()

    print(f"写入 {rows} 行，用时 {time.perf_counter() - t0:.2f}s")
```

<a id="c15"></a>
## 15　进阶：VBA 宏调用与 Python 互调

### 15.1　Python 调 VBA（最常用的集成方式）

```python
with xw.App(visible=False, add_book=False) as app:
    app.display_alerts = False
    book = app.books.open(r"D:\out\自动报表.xlsm")
    try:
        book.sheets["参数"].range("B2").value = "2026-10"
        book.macro("Module1.RefreshAll")()        # 触发宏：刷新数据 + 重算 + 排版
        book.macro("Module1.ExportPdf")("D:\\out\\报表.pdf")
        book.save()
    finally:
        book.close()
```

| 要点 | 说明 |
|---|---|
| 宏名格式 | `"模块名.宏名"`；跨工作簿用 `"工作簿名.xlsm!模块.宏"` |
| 参数传递 | 直接跟在调用括号里，按 VBA 形参顺序；类型需匹配（数值/字符串/布尔） |
| 返回值 | VBA `Function` 的返回值即 Python 收到的对象；`Sub` 返回 `None` |
| 前置条件 | 工作簿必须是 .xlsm / .xlsb / .xls，且宏未被安全策略禁用 |
| 异步性 | `macro()` 调用是**同步阻塞**的，宏跑完才返回；宏里若有 `DoEvents` 循环可能卡住 |

### 15.2　VBA 调 Python（RunPython）

反向调用需要安装 xlwings 加载项（xlwings addin install），然后在 VBA 里写：

```vba
' VBA 侧
Sub CallPython()
    RunPython "import mymodule; mymodule.main()"
End Sub
```

```python
# Python 侧 mymodule.py
import xlwings as xw

def main():
    wb = xw.Book.caller()          # 拿到"调用我的那个工作簿"
    wb.sheets[0].range("A1").value = "来自 Python"
    wb.sheets[0].range("A2").value = [[1, 2], [3, 4]]
```

| 约定 | 说明 |
|---|---|
| `xw.Book.caller()` | 只能在被 VBA 调起时使用，否则抛错 |
| `book.set_mock_caller()` | 本地调试用：让 `caller()` 指向指定文件，便于脱离 Excel 调试 |
| 模块路径 | Python 模块需在 `PYTHONPATH` 或工作簿同目录 |

> **本文范围说明**　VBA 调 Python 需要安装加载项并改动 Excel 配置，属于部署环节，本节仅给出标准写法；实际落地请以 xlwings 官方文档的 add-in 章节为准。日常自动化里，“Python 为主、调用 VBA 宏”的 15.1 模式已经够用且更易维护。

<a id="c16"></a>
## 16　异常处理与排错手册

### 16.1　实测报错速查

| 报错信息 | 触发场景 | 处置 |
|---|---|---|
| `KeyError: '.csv'` | `book.save("x.csv")` | 改用 `book.api.SaveAs(路径, FileFormat=6)` 或 pandas |
| `FileNotFoundError: No such file: '...'` | 路径不存在 / 相对路径解析错 | 统一用 `os.path.abspath()` 拼绝对路径 |
| `com_error: 不能设置类 Application 的 Calculation 属性` | 没有打开任何工作簿时设 `app.calculation` | 先 `books.open()` 或 `books.add()`，再设置 |
| `com_error: 无法运行"...宏"。可能是因为该宏在此工作簿中不可用，或者所有的宏都被禁用` | 宏名错 / 无此宏 / 宏被禁用 | 核对 `模块名.宏名`；检查信任中心宏设置 |
| `com_error: 不信任到 Visual Basic Project 的程序访问` | 访问 `book.api.VBProject` | 需在信任中心勾选“信任对 VBA 工程对象模型的访问”；仅读写 VBA 代码时需要 |
| `com_error: 类 Workbook 的 SaveAs 方法无效` | `SaveAs(..., FileFormat=62)`（CSV UTF-8） | 该版本不支持，改用 `FileFormat=6` 或 pandas 写 UTF-8-BOM |
| `Exception: Could not activate App! Try to instantiate the App with visible=True.` | 隐藏实例下 `sheet.activate()/select()` | 改用 `book.api.Sheets("名").Activate()`，或 `visible=True` |
| `UnicodeDecodeError: 'utf-8' codec can't decode byte ...` | `sheet.to_html()`（中文环境） | 改用 `book.api.SaveAs(路径, FileFormat=44)` |
| `NotImplementedError` | `book.json()`（Windows） | 逐表读取后自己组装 JSON |
| 脚本长时间无响应 | `formula2` 赋值；或弹出了不可见对话框 | 改用 `formula`；确保 `display_alerts=False`，并给脚本加超时 |

### 16.2　“没有报错但结果不对”的四种情况

| 现象 | 原因 | 修正 |
|---|---|---|
| 写入的数据跑到右边去了 | 一维列表默认横向写入 | 二维列表或 `options(transpose=True)` |
| 订单号前导零消失 | 形如数字的字符串被 Excel 转成数值 | 写入前 `number_format = "@"` |
| 只读打开后修改“保存成功”但文件没变 | 只读模式下 `save()` **静默无效**（实测 A1 未变） | 保存前断言 `not book.api.ReadOnly` |
| 中文变乱码 / 列错位 | CSV 是 UTF-8 无 BOM，被按 GBK 解码 | 改存 UTF-8-BOM，或用 pandas 指定编码 |

### 16.3　推荐的三层防御

```python
import os
import xlwings as xw

path = os.path.abspath(r"D:\out\报表.xlsx")

app = xw.App(visible=False, add_book=False)
app.display_alerts = False
book = None
try:
    book = app.books.open(path, update_links=False)

    # 第 1 层：前置校验
    if book.api.ReadOnly:
        raise PermissionError(f"文件处于只读状态，无法写入：{path}")

    sheet = book.sheets[0]
    sheet.range("A1").value = "写入测试"

    # 第 2 层：保存后回读校验
    book.save()
    if sheet.range("A1").value != "写入测试":
        raise RuntimeError("保存后回读不一致，请检查文件是否被占用")

except Exception:
    # 第 3 层：记录现场再抛出
    print(f"处理失败：{path}")
    raise
finally:
    if book is not None:
        try:
            book.close()
        except Exception:
            pass
    app.quit()
```

### 16.4　进程残留的清理

脚本异常退出后常留下隐藏的 EXCEL.EXE。先用 xlwings 自省，确认是自己的实例再处理：

```python
import xlwings as xw

for app in xw.apps:
    print("PID", app.pid, "visible=", app.visible,
          "books=", [b.name for b in app.books])
```

> **不要盲目杀进程**　用户可能正在编辑重要文件。只清理 visible=False 且工作簿是自己临时文件的实例；确定后用 app.kill() 或任务管理器按 PID 结束。

<a id="c17"></a>
## 17　最佳实践与反模式清单

### 17.1　十二条实践

1. 显式建 App：app = xw.App(visible=False, add_book=False)，不用无参 xw.Book()。
2. app 与 book 分层 try/finally：先关 book 再 quit()，顺序反了会残留进程。
3. 一律绝对路径，并在开头检查 os.path.exists。
4. display_alerts=False 常开，让脚本永不被弹窗卡住。
5. 批量读写，杜绝逐格循环。
6. 文本列先设格式再写值，保住编号类字段。
7. CSV 统一 UTF-8-BOM 或 GBK，并在读侧显式声明编码。
8. .xlsm 保存前断言扩展名，防宏丢失。
9. 只读打开生产文件（read_only=True）做校验类任务。
10. 保存后回读校验关键单元格，尤其是无人值守任务。
11. 先用原生 API，再用 .api 兜底，并给 .api 代码加注释说明常量含义。
12. 不要在服务端/容器里依赖 xlwings，那里没有桌面 Excel。

### 17.2　八条反模式

| 反模式 | 后果 |
|---|---|
| `sheet.range("A1").value = ...` 放在 for 循环里 | 性能差 100 倍以上 |
| `book.save("out.csv")` | 直接崩：`KeyError` |
| 用 `xw.Book()` 无人值守跑批 | 可能挂到用户实例上，互相干扰 |
| 不写 `finally` | 异常后进程堆积、文件被锁 |
| 把 `formula2` 当普通公式用 | 可能整段卡死 |
| 用 xlwings 读百万行 CSV | 内存与耗时都不可接受，应上 pandas |
| 只读打开后直接 `save()` | 无报错但修改丢失 |
| 依赖 WPS 表格运行 xlwings | COM 接口不完整，行为不可预期 |

<a id="c18"></a>
## 附录 A　API 速查表

下列签名取自 xlwings 0.37.8 实际反射结果，可直接对照使用。

### A.1　模块级函数与集合

| 用法 | 说明 |
|---|---|
| `xw.App(visible, spec, add_book)` | 新建 Excel 进程 |
| `xw.Book(路径)` / `xw.Book()` | 附着/打开工作簿（注意实例附着行为） |
| `xw.apps` / `xw.books` | 所有进程 / 所有工作簿集合 |
| `xw.sheets` / `xw.sheets.active` | 活动工作簿的所有表 / 活动表 |
| `xw.load(range)` | 把带表头的区域读成对象列表，支持属性访问 |
| `xw.view(obj)` | 把 DataFrame/列表在 Excel 里打开查看（交互场景） |

```python
objs = xw.load(sheet.range("J1:L3"))
print([(o.name, o.age, o.city) for o in objs])
# [('张三', 30.0, '北京'), ('李四', 25.0, '上海')]
```

### A.2　App

| 成员 | 说明 |
|---|---|
| `visible / pid / version / hwnd` | 只读属性，进程信息 |
| `screen_updating / display_alerts / interactive` | 性能与弹窗开关 |
| `calculation` | `"automatic"/"manual"/"semiautomatic"`；需先有工作簿 |
| `enable_events / cut_copy_mode` | VBA 事件与剪贴板模式 |
| `books / selection / range()` | 集合、选区、活动表上的区域 |
| `calculate() / macro() / alert()` | 重算、全局宏、原生对话框 |
| `activate() / quit() / kill()` | 窗口激活、退出、强杀 |

### A.3　Book

| 成员 | 说明 |
|---|---|
| `save(path=None, password=None)` | 保存/另存；扩展名限制见 6.3 |
| `close()` | 关闭，不保存 |
| `macro(name)` | 取得宏，返回可调用对象 |
| `to_pdf(path, include, exclude, layout, show, quality)` | 导出 PDF |
| `render_template(**data)` | Jinja2 模板渲染 |
| `name / fullname / sheet_names / sheets` | 文件与表信息 |
| `app / api / selection` | 所属进程、原生对象、选区 |
| `names` | 定义名称集合，`.add(名字, refers_to)` |
| `activate() / set_mock_caller()` | 激活窗口 / 调试用 caller 指向 |

### A.4　Sheet

| 成员 | 说明 |
|---|---|
| `range(cell1, cell2=None)` / `cells(r, c)` / `sheet["A1"]` | 取区域 |
| `name / index / book / visible` | 表信息 |
| `copy(before, after, name)` / `delete()` / `move(before, after)` | 复制、删除、移动 |
| `clear() / clear_contents() / clear_formats()` | 三档清除 |
| `autofit(axis=None)` | 自动列宽/行高 |
| `freeze_panes.freeze_at("A2")` / `.unfreeze()` | 冻结窗格 |
| `used_range / show_gridlines / page_setup` | 已用区域、网格线、页面设置 |
| `tables / charts / pictures / shapes / pivot_tables / names` | 各类集合 |
| `to_pdf() / to_html() / activate() / select()` | 导出与视图（to_html 有编码坑） |

### A.5　Range（按功能分组）

| 功能 | 成员 |
|---|---|
| 定位 | `address`、`offset(r,c)`、`resize(r,c)`、`end(方向)`、`expand(mode)`、`current_region`、`last_cell`、`shape`、`size`、`row`、`column` |
| 读写 | `value`、`raw_value`、`options(...)`、`formula`、`formula2`、`formula_array`、`has_array` |
| 格式 | `color`、`font`、`number_format`、`column_width`、`row_height`、`wrap_text`、`horizontal_alignment`、`vertical_alignment`、`adjust_indent()`、`borders`、`characters` |
| 结构 | `merge()/unmerge()/merge_cells/merge_area`、`insert(shift,copy_origin)`、`delete(shift)`、`clear()/clear_contents()/clear_formats()`、`group()/ungroup()`、`move(destination)` |
| 数据 | `find()`、`replace_all()`、`sort(keys,ascending,has_headers)`、`remove_duplicates(columns,has_headers)`、`autofilter`、`data_validation`、`conditional_formats`、`table` |
| 搬运 | `copy(destination)`、`paste(paste,operation,skip_blanks,transpose)`、`copy_from(source,copy_type)`、`copy_picture()`、`autofill(destination,type_)` |
| 注释链接 | `add_note(text)`、`add_comment(text)`、`comment`、`note`、`add_hyperlink(address,text,tip)`、`hyperlink` |
| 导出及其他 | `to_png(path)`、`to_pdf(...)`、`select()`、`api`、`sheet` |

<a id="c19"></a>
## 附录 B　FileFormat 常量与格式对照

| 常量名 | 值 | 格式 |
|---|---|---|
| `xlOpenXMLWorkbook` | 51 | .xlsx |
| `xlOpenXMLWorkbookMacroEnabled` | 52 | .xlsm |
| `xlExcel12` | 50 | .xlsb |
| `xlOpenXMLTemplate` / `MacroEnabled` | 54 / 53 | .xltx / .xltm |
| `xlOpenXMLAddIn` | 55 | .xlam |
| `xlWorkbookNormal` | -4143 | .xls |
| `xlCSV` | 6 | .csv（ANSI，中文=GBK） |
| `xlCSVUTF8` | 62 | .csv（UTF-8）；**本机实测不可用** |
| `xlUnicodeText` | 42 | Unicode 文本（UTF-16，制表符分隔） |
| `xlHtml` | 44 | .html |
| `xlTextWindows` | 20 | Windows 文本 |

用法：book.api.SaveAs(路径, FileFormat=xw.constants.FileFormat.xlCSV) 或直接传数字。

<a id="c20"></a>
## 附录 C　实测结论索引

本文全部结论均在本机实测得出（Windows / Excel 16.0 / xlwings 0.37.8），关键数据汇总如下，便于日后复核：

| # | 结论 | 依据 |
|---|---|---|
| 1 | 一维列表赋值给纵向区域会横向铺开 | 写 A2 = ["张三","李四","王五"] → 落在 A2:C2 |
| 2 | 数字一律读成 float | A1=1 读回 1.0 |
| 3 | `numbers=int` 是截断 | 0.123456789 → 0 |
| 4 | `numbers=str` 救不回前导零 | "00123" → '123.0' |
| 5 | 文本格式必须先设后写 | 先 number_format="@" 再写 → 读回 '00123' |
| 6 | `book.save(".csv")` 抛 KeyError | KeyError: '.csv' |
| 7 | SaveAs FileFormat=62 报“方法无效” | 本机 Office 版本不支持 |
| 8 | SaveAs FileFormat=6 输出 GBK 编码 | 字节 `\xb6\xa9\xb5\xa5...`，utf-8 解码失败 |
| 9 | UTF-8 无 BOM 的 CSV 打开即乱码 | 表头变 '璁㈠崟鍙?瀹㈡埛' |
| 10 | UTF-8 带 BOM 与 GBK 均正常 | 中文可读 |
| 11 | CSV 打开后 `00123` → `123.0` | 类型自动推断 |
| 12 | 隐藏实例下 `activate()/select()` 失败 | Could not activate App! |
| 13 | `book.api.Sheets("名").Activate()` 可行 | ActiveSheet.Name == '数据' |
| 14 | 无工作簿时设 `calculation` 报错 | 不能设置类 Application 的 Calculation 属性 |
| 15 | 只读打开后 `save()` 静默失败 | 保存后 A1 仍为原值 |
| 16 | 逐格 vs 批量差约 195 倍 | 5.28s vs 0.027s（2000 格） |
| 17 | 20000×8 批量写 0.74s / 读 0.12s | NumPy 数组 |
| 18 | `book.json()` 在 Windows 未实现 | NotImplementedError |
| 19 | `sheet.to_html()` 中文环境报 UnicodeDecodeError | 需改用 SaveAs 44 |
| 20 | 宏不存在时报“该宏在此工作簿中不可用…” | com_error 原文见 11.2 |
| 21 | `xw.Book()` 会附着到已运行的 Excel 实例 | 返回 app pid = 用户实例 PID |
| 22 | 不带位置的 `sheets.add()` 插在活动表之前 | 顺序由 ['一月'] 变 ['二月','一月'] |

---

本文档所有代码基于 xlwings 0.37.8 + Excel 16.0 实测；API 随版本演进，升级后如遇行为差异，请以 inspect.signature() 反射结果与官方文档为准。

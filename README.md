# frida-page-watch

用 Frida 的 `MemoryAccessMonitor` 监视某个地址所在的整个内存页，抓「谁读了它 / 谁写了它」。

等效于硬件观察点（watchpoint），但不受 CPU 调试寄存器数量限制 —— 一整页都能盯。

## 和硬件断点的区别

| | 硬件断点 | MemoryAccessMonitor |
|---|---|---|
| 范围 | 单个地址，最多 4 个 | 一整页 |
| 线程 | 需要 per-thread 设置 | 进程级，跨所有线程 |
| 触发粒度 | 精确到字节 | 按页 |
| 命中后 | 自动继续 | 页保护被改回，需要重新 enable |

## 原理

```
mprotect(page, PAGE_NOACCESS)
    ↓
任何访问触发 SIGSEGV
    ↓
Frida 的信号处理器接管
    ↓
回调里拿到 details
    ↓
恢复页保护，把执行流放回去
```

`details` 有三个关键字段：

| 字段 | 含义 |
|---|---|
| `operation` | `read` / `write` / `execute` |
| `from` | 发起访问的那条指令的 PC |
| `address` | 被访问的地址 |

`from` 是最有价值的：它直接告诉你是谁在碰这块内存。配合 `Process.findModuleByAddress(from)` 就能定位到 `模块名 + 偏移`，再配 `Instruction.parse(from)` 反汇编那一条，读写意图一眼就出来。

## 自动重挂

页保护一旦被改回，下一次访问就不会再触发了。所以每次命中后要用 `setTimeout` 重新 `enable`：

```js
setTimeout(function () {
    rearming = false;
    if (!active) return;
    armMonitor();
}, CFG.reenabelDelayMs);
```

`reenabelDelayMs: 30` 是重挂延迟。太短会跟信号处理竞争（上一个还没恢复完就重新设保护），太长会漏掉密集访问。30ms 是实测能兼顾两者的值。

## 什么时候有用

- 某个值在内存里被改了，但找不到写入点（值变了，`mprotect` 或断点又打不上）
- 某个结构体被谁引用（追踪读方，比追写方难得多）
- 目标是加壳 / 反调试样本，硬件断点被检测到，需要换个思路

## 输出

```
====== 第 3 次访问 ======
 操作   : read
 访问点 : 0x7f3a2c1d40  [libtarget.so+0x2d40]
 指令   : ldr w8, [x0, #0x10]
 地址   : 0x6facf0d2e0
 当前值 : 12345
 线程   : 8842
======================
```

命中数到 `maxHits` 或超时 `giveUpMs` 后自动 `shutdown`，`MemoryAccessMonitor.disable()`，脚本彻底静止，不留后台开销。

## 配置

```js
var CFG = {
    targetAddress: "0x6FACF0D2E0",   // 目标地址
    maxHits: 50000,                   // 抓多少次收工
    giveUpMs: 300000000,              // 超时放弃
    reenabelDelayMs: 30,              // 重挂延迟
};
```

`giveUpMs` 那个值是刻意写大的 —— 用来验证「这个地址到底有没有人碰」。如果一个访问都抓不到，说明它是死副本，或者值来自别处（比如寄存器里算出来的，不是从内存读的）。

## 注意

- 只能盯**已映射**的页。地址未映射会直接报错，脚本里会先 `Process.findRangeByAddress` 确认。
- `protect` 失败一般是特殊映射（`memfd`、`ashmem`、GPU buffer / `dmabuf`），这类页改不了保护属性，`mprotect` 这条路走不通。
- 触发是**按页**的。同一个地址页内的其他变量访问也会命中，需要自己按 `address` 过滤。
- `maxHits` 设太大会拖慢目标，先用小值试探真实访问频率。
- 只捕获用户态访问，内核态访问（`copy_to_user` 之类）不会触发 SIGSEGV。

## 用法

```bash
frida -U -f <包名> -l rw-breakpoint.js --no-pause
```

或者 attach 到已运行的进程：

```bash
frida -U <包名> -l rw-breakpoint.js
```
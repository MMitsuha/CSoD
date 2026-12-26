<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="CSoD — 基于 BootVid 内核绘制接口的彩色蓝屏实验" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

[![Release](https://img.shields.io/github/v/release/MMitsuha/CSoD?style=flat-square&color=ec4899)](https://github.com/MMitsuha/CSoD/releases/tag/1.0)
![Language](https://img.shields.io/badge/C%20%2F%20C%2B%2B-KMDF%20%2F%20Win32-555555?style=flat-square)
![Subsystem](https://img.shields.io/badge/kernel-BootVid%20Inbv-A855F7?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-x86%20%2F%20x64-0078D6?style=flat-square)

<p>
  <strong>彩色的蓝屏！Color Screen of Death (CSoD)</strong><br>
  通过 Windows 内核 <code>Inbv*</code>（BootVid）未文档化绘制接口接管 640×400 16 色显示缓冲，实现自定义文字、纯色或动态彩色轮换的停机屏幕实验。
</p>

<p>
  <a href="#实现原理">实现原理</a> ·
  <a href="#通信接口与配色表">通信接口与配色表</a> ·
  <a href="#使用与构建">使用与构建</a> ·
  <a href="#项目结构">项目结构</a>
</p>

</div>

> [!CAUTION]
> **仅限虚拟机 / 隔离测试环境运行！**
> 触发 CSoD 后，驱动会执行 `_disable()` 关闭中断、调用 `KeRaiseIrqlToDpcLevel()` 提升 IRQL 至 `DISPATCH_LEVEL`，接管 `bootvid` 显示控制权并进入 `while (TRUE)` 无限循环，**系统将彻底冻结且无法恢复，只能强制重启**，存在未保存数据丢失或文件系统损坏风险。此外，BootVid `Inbv*` 绘制依赖传统 VGA / BootVid 环境（如 Windows 7 或兼容的虚拟机显示模式），请勿在宿主机上测试。

---

## 实现原理

Windows 内核通过 `bootvid.dll` 导出的 `Inbv*` 系列函数（声明于 [`CSoD/BOOTVID.h`](CSoD/BOOTVID.h)）在引导与经典蓝屏阶段直接绘制 `640 × 400` 像素（16 色调色板、`8 × 16` 字符即 `80 × 25` 文本网格）的画面。`CSoD` 驱动利用这些内核接口实现自定义颜色与文本的停机界面：

```mermaid
flowchart LR
    A["CSoDController (用户态)"] -->|"CreateFileW 打开 CSoD 符号链接"| B["Device/CSoD (独占 / DO_BUFFERED_IO)"]
    A -->|"DeviceIoControl(CTL_DO_CSoD, CSoD_DATA)"| C["CSoD.sys DeviceIoControl"]
    C --> D["_disable() + KeRaiseIrqlToDpcLevel()"]
    D --> E["InbvAcquireDisplayOwnership() & InbvResetDisplay()"]
    E --> F["InbvSolidColorFill() + InbvSetTextColor()"]
    F --> G["InbvDisplayString(Data.Text)"]
    G -->|"BV_COLOR_COLORFUL (255)"| H["循环切换 16 色重绘"]
    G -->|"固定颜色 (0..15)"| I["while (TRUE) __nop() 停机"]
```

> [!NOTE]
> **源码宏开关说明**：在当前 [`CSoD/CSoD.c`](CSoD/CSoD.c) 中，`#define _CSoD_ON_LOAD TRUE` 处于开启状态——直接从源码编译加载时会在 `DriverEntry` 立即触发循环彩色画面；如需改为等待用户态通过 `CTL_DO_CSoD` 触发（与 [`CSoDLib/README.txt`](CSoDLib/README.txt) 及 [`CSoDController/Main.cpp`](CSoDController/Main.cpp) 配套），请先将 `_CSoD_ON_LOAD` 改为 `FALSE` 后重新编译，或直接使用预编译的 [`CSoDLib/`](CSoDLib/) / [Release 1.0](https://github.com/MMitsuha/CSoD/releases/tag/1.0)。

---

## 通信接口与配色表

共享协议定义在 [`CSoD/ControlCode.h`](CSoD/ControlCode.h)（同步分发于 [`CSoDLib/ControlCode.h`](CSoDLib/ControlCode.h)）：

- **设备名 / 符号链接**：`\Device\CSoD` → `\\.\CSoD`（独占设备，同时仅允许打开一个句柄）
- **控制码**：`CTL_DO_CSoD` = `CTL_CODE(FILE_DEVICE_UNKNOWN, 0x1C05, METHOD_BUFFERED, FILE_WRITE_ACCESS)`
- **载荷结构 `CSoD_DATA`**（文本缓冲区大小 `(640 / 8) * (400 / 16) = 2000` 字节）：

```c
typedef struct _CSoD_DATA
{
    UCHAR BackColor;   // 背景色（0..15 或 BV_COLOR_COLORFUL 动态变化）
    UCHAR TextColor;   // 文字色（0..15 或 BV_COLOR_COLORFUL 动态变化）
    CHAR  Text[2000];  // 80×25 字符文本内容
} CSoD_DATA, *PCSoD_DATA;
```

### BootVid 颜色常量

| 值 | 常量 | 值 | 常量 |
| :---: | :--- | :---: | :--- |
| `0` | `BV_COLOR_BLACK` | `9` | `BV_COLOR_LIGHT_RED` |
| `1` | `BV_COLOR_RED` | `10` | `BV_COLOR_LIGHT_GREEN` |
| `2` | `BV_COLOR_GREEN` | `11` | `BV_COLOR_YELLOW` |
| `3` | `BV_COLOR_BROWN` | `12` | `BV_COLOR_LIGHT_BLUE` |
| `4` | `BV_COLOR_BLUE` | `13` | `BV_COLOR_LIGHT_MAGENTA` |
| `5` | `BV_COLOR_MAGENTA` | `14` | `BV_COLOR_LIGHT_CYAN` |
| `6` | `BV_COLOR_CYAN` | `15` | `BV_COLOR_WHITE` |
| `7` | `BV_COLOR_DARK_GRAY` | `16` | `BV_COLOR_NONE` |
| `8` | `BV_COLOR_LIGHT_GRAY` | `255` | `BV_COLOR_COLORFUL`（16 色动态循环） |

---

## 使用与构建

### 1. 使用预编译版本（Releases / CSoDLib）

可从 [Release 1.0 (`Colorful Screen!`)](https://github.com/MMitsuha/CSoD/releases/tag/1.0) 或仓库内 [`CSoDLib/`](CSoDLib/) 获取 `CSoD_x64.sys`、`CSoD_x86.sys` 与 `ControlCode.h`。在隔离测试虚拟机中加载驱动后，即可参考 [`CSoDController/Main.cpp`](CSoDController/Main.cpp) 通过 IOCTL 触发：

```cpp
#include <Windows.h>
#include "ControlCode.h"

int wmain()
{
    HANDLE hDevice = CreateFileW(
        L"\\\\.\\CSoD", GENERIC_ALL, 0, NULL,
        OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);

    if (hDevice != INVALID_HANDLE_VALUE)
    {
        CSoD_DATA Data = { 0 };
        Data.BackColor = BV_COLOR_COLORFUL;
        Data.TextColor = BV_COLOR_COLORFUL;
        strcpy_s(Data.Text, "Hello World!");

        DWORD dwReturned = 0;
        DeviceIoControl(hDevice, CTL_DO_CSoD, &Data, sizeof(Data), NULL, 0, &dwReturned, NULL);
    }

    return GetLastError();
}
```

### 2. 从源码构建

- **环境要求**：Visual Studio 2019（`v142`）+ Windows Driver Kit (WDK) 10（`WindowsKernelModeDriver10.0`，目标平台 Windows 7）
- 打开 [`CSoD.sln`](CSoD.sln)，选择 `Release | x64` 或 `Release | x86` 编译 `CSoD`（驱动）与 `CSoDController`（用户态控制端）。

---

## 项目结构

```text
CSoD/
├── CSoD.sln                         # Visual Studio 解决方案（驱动 + 控制端）
├── CSoD/                            # 内核 KMDF 驱动（C）
│   ├── CSoD.c                       # DriverEntry、DeviceIoControl、BootVid 绘制与多核 DPC 辅助
│   ├── BOOTVID.h                    # Inbv* 未文档化内核接口与 16 色常量声明
│   ├── ControlCode.h                # CTL_DO_CSoD 控制码与 CSoD_DATA 结构体
│   ├── Includes.h                   # 内存池标签 'DoSC' 与公共头文件
│   └── CSoD.vcxproj
├── CSoDController/                  # 用户态触发示例（C++）
│   ├── Main.cpp / Includes.hpp
│   └── CSoDController.vcxproj
├── CSoDLib/                         # 预编译开发包与使用说明
│   ├── ControlCode.h
│   ├── CSoD_x64.sys / CSoD_x86.sys
│   └── README.txt
└── CSoDLib.7z                       # 预编译压缩包
```

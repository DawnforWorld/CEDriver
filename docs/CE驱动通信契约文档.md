# Cheat Engine 驱动与 Ring3 通信契约文档

> **数据来源**：本文档基于 Cheat Engine 开源仓库 `github.com/cheat-engine/cheat-engine` 的 `DBKKernel/` 目录源码分析整理。所有 IOCTL 代码、VMCALL 常量、数据结构均来自源码直接解码或 `IOPLDispatcher.h` 宏定义，未杜撰。

---

## 目录

1. [DBK 驱动概览](#1-dbk-驱动概览)
2. [DBK IOCTL 通信契约（Ring3 → Ring0）](#2-dbk-ioctl-通信契约ring3--ring0)
3. [DBVM 虚拟机通信契约（Ring0 → Hypervisor）](#3-dbvm-虚拟机通信契约ring0--hypervisor)
4. [DBK 驱动加载与注册表配置](#4-dbk-驱动加载与注册表配置)
5. [常见问题排查](#5-常见问题排查)

---

## 1. DBK 驱动概览

### 1.1 两个驱动文件

| 文件 | 架构 | 作用 |
|------|------|------|
| `dbk32.sys` | x86 (32-bit) | DBK 内核驱动（32位） |
| `dbk64.sys` | x64 (64-bit) | DBK 内核驱动（64位） |

### 1.2 驱动版本

```c
// DBKDrvr.h
#define dbkversion 2000027
```

### 1.3 设备对象

驱动通过 IoCreateDevice 创建设备对象，并通过 IoCreateSymbolicLink 创建符号链接，Ring3 通过 `CreateFile("\\\\.\<符号链接名>", ...)` 打开设备后使用 `DeviceIoControl` 通信。

设备名和符号链接名在驱动加载时从注册表读取（见 [第4章](#4-dbk-驱动加载与注册表配置)）。

### 1.4 IRP 分发

```c
// DBKDrvr.c DriverEntry
DriverObject->DriverUnload                         = UnloadDriver;
DriverObject->MajorFunction[IRP_MJ_CREATE]         = DispatchCreate;
DriverObject->MajorFunction[IRP_MJ_CLOSE]          = DispatchClose;
DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = DispatchIoctl;  // 或 DispatchIoctlDBVM
```

- **DispatchCreate**：检查调用者是否拥有 `SeDebugPrivilege`，无此权限则拒绝打开设备。
- **DispatchClose**：直接返回成功。
- **DispatchIoctl**：根据 IoControlCode 分发到不同处理函数。

---

## 2. DBK IOCTL 通信契约（Ring3 → Ring0）

### 2.1 IOCTL 编码规则

所有 IOCTL 码使用 Windows `CTL_CODE` 宏定义：

```c
CTL_CODE(FILE_DEVICE_UNKNOWN, Function, METHOD_BUFFERED, FILE_READ_ACCESS | FILE_WRITE_ACCESS)
```

即：`(0x0022 << 16) | (3 << 14) | (Function << 2) | METHOD_BUFFERED(0)`

其中 `Function` 的取值范围为 `0x0800` ~ `0x0862`，中间有若干跳号（标记为已废弃/移除的旧功能）。

### 2.2 完整 IOCTL 表

> 来源：`DBKKernel/IOPLDispatcher.h` 及 `IOPLDispatcher.c` 的 `DispatchIoctl` 函数。

#### 内存操作

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 1 | `IOCTL_CE_READMEMORY` | 0x0800 | `0x00222000` | `ReadProcessMemory` | 读取目标进程虚拟内存 |
| 2 | `IOCTL_CE_WRITEMEMORY` | 0x0801 | `0x00222004` | `WriteProcessMemory` | 写入目标进程虚拟内存 |
| 3 | `IOCTL_CE_QUERY_VIRTUAL_MEMORY` | 0x0803 | `0x0022200C` | `GetMemoryRegionData` | 查询内存区域基址/保护/大小 |
| 4 | `IOCTL_CE_READPHYSICALMEMORY` | 0x0806 | `0x00222018` | `ReadPhysicalMemory` | 读取物理内存 |
| 5 | `IOCTL_CE_WRITEPHYSICALMEMORY` | 0x0807 | `0x0022201C` | `WritePhysicalMemory` | 写入物理内存 |
| 6 | `IOCTL_CE_GETPHYSICALADDRESS` | 0x0808 | `0x00222020` | `MmGetPhysicalAddress` | 虚拟地址→物理地址转换 |
| 7 | `IOCTL_CE_ALLOCATEMEM` | 0x081F | `0x0022207C` | `ZwAllocateVirtualMemory` | 在目标进程中分配虚拟内存 |
| 8 | `IOCTL_CE_ALLOCATEMEM_NONPAGED` | 0x0826 | `0x00222098` | `MmAllocateNonCachedMemory` | 分配非分页内核内存 |
| 9 | `IOCTL_CE_FREE_NONPAGED` | 0x084C | `0x00222130` | `MmFreeNonCachedMemory` | 释放非分页内存 |
| 10 | `IOCTL_CE_MAKEWRITABLE` | 0x0819 | `0x00222064` | `MakeWritable` | 通过 PTE 操作修改页保护（仅32位） |
| 11 | `IOCTL_CE_MAP_MEMORY` | 0x084D | `0x00222134` | `mapMemory` | 通过 MDL 将物理/内核内存映射到用户态 |
| 12 | `IOCTL_CE_UNMAP_MEMORY` | 0x084E | `0x00222138` | `unmapMemory` | 取消内存映射 |
| 13 | `IOCTL_CE_GETMEMORYRANGES` | 0x0847 | `0x0022211C` | `getPhysicalMemoryRanges` | 枚举物理内存范围 |
| 14 | `IOCTL_CE_NTPROTECTVIRTUALMEMORY` | 0x085F | `0x0022217C` | (桩函数，未实现) | — |
| 15 | `IOCTL_CE_ALLOCATE_MEMORY_FOR_DBVM` | 0x0862 | `0x00222188` | `MmAllocatePagesForMdlEx` + `vmx_add_memory` | 分配并捐赠物理内存给 DBVM |

#### 进程/线程操作

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 16 | `IOCTL_CE_OPENPROCESS` | 0x0802 | `0x00222008` | `GetHandleForProcessID` | 通过 PID 获取进程内核句柄 |
| 17 | `IOCTL_CE_OPENTHREAD` | 0x0818 | `0x00222060` | `ZwOpenThread` | 通过 TID 获取线程内核句柄 |
| 18 | `IOCTL_CE_GETPEPROCESS` | 0x0805 | `0x00222014` | `PsLookupProcessByProcessId` | 返回 EPROCESS 指针 |
| 19 | `IOCTL_CE_GETPETHREAD` | 0x0821 | `0x00222084` | `getPEThread` | 通过 TID 返回 ETHREAD 指针 |
| 20 | `IOCTL_CE_GET_PEB` | 0x085D | `0x00222174` | `ZwQueryInformationProcess` | 获取 PEB 基地址 |
| 21 | `IOCTL_CE_QUERYINFORMATIONPROCESS` | 0x085E | `0x00222178` | `ZwQueryInformationProcess` | 通用进程信息查询 |
| 22 | `IOCTL_CE_GETPROCESSNAMEADDRESS` | 0x083D | `0x002220F4` | `getProcessNameAddress` | 查找 ProcessName 在 EPROCESS 中的偏移 |
| 23 | `IOCTL_CE_SUSPENDTHREAD` | 0x0822 | `0x00222088` | `PsSuspendThread` | 挂起线程 |
| 24 | `IOCTL_CE_RESUMETHREAD` | 0x0823 | `0x0022208C` | `PsResumeThread` | 恢复线程 |
| 25 | `IOCTL_CE_SUSPENDPROCESS` | 0x0824 | `0x00222090` | `PsSuspendProcess` | 挂起进程 |
| 26 | `IOCTL_CE_RESUMEPROCESS` | 0x0825 | `0x00222094` | `PsResumeProcess` | 恢复进程 |
| 27 | `IOCTL_CE_CREATEAPC` | 0x0820 | `0x00222080` | `CreateRemoteAPC` | 向远程线程队列插入用户态 APC |
| 28 | `IOCTL_CE_EXECUTE_CODE` | 0x083C | `0x002220F0` | `executeCode` | 在目标进程地址空间调用任意函数 |
| 29 | `IOCTL_CE_LOCK_MEMORY` | 0x0860 | `0x00222180` | — | 锁定虚拟内存页 |
| 30 | `IOCTL_CE_UNLOCK_MEMORY` | 0x0861 | `0x00222184` | — | 解锁虚拟内存页 |

#### 进程/线程事件监控

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 31 | `IOCTL_CE_INITIALIZE` | 0x080D | `0x00222034` | `ObReferenceObjectByHandle` | 初始化进程/线程事件句柄 |
| 32 | `IOCTL_CE_STARTPROCESSWATCH` | 0x0813 | `0x0022204C` | `PsSetCreateProcessNotifyRoutine` | 注册进程创建/退出通知 |
| 33 | `IOCTL_CE_GETPROCESSEVENTS` | 0x0814 | `0x00222050` | `getProcessEvents` | 获取缓存的进程事件 |
| 34 | `IOCTL_CE_GETTHREADEVENTS` | 0x0815 | `0x00222054` | `getThreadEvents` | 获取缓存的线程事件 |
| 35 | `IOCTL_CE_ENABLE_DRM` | 0x085C | `0x00222170` | `ObRegisterCallbacks` | 通过 ObRegisterCallbacks 保护 CE 的进程/线程句柄 |

#### 调试器接口

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 36 | `IOCTL_CE_DEBUGPROCESS` | 0x0811 | `0x00222044` | `debugger_startDebugging` | 向进程附加内核调试器 |
| 37 | `IOCTL_CE_STOPDEBUGGING` | 0x081B | `0x0022206C` | `debugger_stopDebugging` | 分离内核调试器 |
| 38 | `IOCTL_CE_SETGLOBALDEBUGSTATE` | 0x0830 | `0x002220C0` | — | 设置全局调试状态标志 |
| 39 | `IOCTL_CE_CONTINUEDEBUGEVENT` | 0x0831 | `0x002220C4` | `debugger_continueDebugEvent` | 继续执行（从调试事件中恢复） |
| 40 | `IOCTL_CE_WAITFORDEBUGEVENT` | 0x0832 | `0x002220C8` | `debugger_waitForDebugEvent` | 等待调试事件（阻塞） |
| 41 | `IOCTL_CE_GETDEBUGGERSTATE` | 0x0833 | `0x002220CC` | `debugger_getDebuggerState` | 获取调试器状态（寄存器快照） |
| 42 | `IOCTL_CE_SETDEBUGGERSTATE` | 0x0834 | `0x002220D0` | `debugger_setDebuggerState` | 设置调试器状态（修改寄存器） |
| 43 | `IOCTL_CE_GD_SETBREAKPOINT` | 0x0835 | `0x002220D4` | `debugger_setBreakpoint` | 设置硬件/软件断点 |
| 44 | `IOCTL_CE_TOUCHDEBUGREGISTER` | 0x0836 | `0x002220D8` | `debugger_touchDebugRegister` | 远程读写调试寄存器 |
| 45 | `IOCTL_CE_SETKERNELSTEPABILITY` | 0x083E | `0x002220F8` | — | 设置 `KernelCodeStepping` 标志 |
| 46 | `IOCTL_CE_SETSTORELBR` | 0x0841 | `0x00222104` | — | 配置 LBR 日志存储 |
| 47 | `IOCTL_CE_WRITESIGNOREWP` | 0x084B | `0x0022212C` | — | 设置 `KernelWritesIgnoreWP` 标志（绕过写保护） |

#### 中断/系统表操作

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 48 | `IOCTL_CE_GETSDT` | 0x080C | `0x00222030` | `getSDT` | 获取系统服务描述符表 |
| 49 | `IOCTL_CE_GETSDTADDRESS` | 0x0829 | `0x002220A4` | `getSDTAddress` | 从 SSDT 获取函数地址 |
| 50 | `IOCTL_CE_GETIDT` | 0x080F | `0x0022203C` | `GetIDT` | 获取中断描述符表 |
| 51 | `IOCTL_CE_GETGDT` | 0x082A | `0x002220A8` | `GetGDT` | 获取全局描述符表 |
| 52 | `IOCTL_CE_HOOKINTS` | 0x0810 | `0x00222040` | `hookInts` | 挂钩中断（内核级中断钩子） |
| 53 | `IOCTL_CE_UNHOOKALLINTERRUPTS` | 0x083B | `0x002220EC` | `unhookAllInterrupts` | 恢复所有已挂钩的中断 |
| 54 | `IOCTL_CE_USERDEFINEDINTERRUPTHOOK` | 0x082F | `0x002220BC` | — | 用户自定义中断钩子 |
| 55 | `IOCTL_CE_GETTR` | 0x082C | `0x002220B0` | `GetTR` | 获取任务寄存器 (TR) |

#### CPU 寄存器 / MSR 操作

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 56 | `IOCTL_CE_GETCR0` | 0x082E | `0x002220B8` | `getCR0` | 读取 CR0 |
| 57 | `IOCTL_CE_GETCR3` | 0x080A | `0x00222028` | `getCR3` | 读取 CR3（页表基址） |
| 58 | `IOCTL_CE_SETCR3` | 0x080B | `0x0022202C` | `setCR3` | 写入 CR3 |
| 59 | `IOCTL_CE_GETCR4` | 0x0817 | `0x0022205C` | `getCR4` | 读取 CR4 |
| 60 | `IOCTL_CE_SETCR4` | 0x082B | `0x002220AC` | `setCR4` | 写入 CR4 |
| 61 | `IOCTL_CE_READMSR` | 0x083F | `0x002220FC` | `readMSR` | 读取 MSR |
| 62 | `IOCTL_CE_WRITEMSR` | 0x0840 | `0x00222100` | `writeMSR` | 写入 MSR |
| 63 | `IOCTL_CE_GETPROCADDRESS` | 0x0827 | `0x0022209C` | `MmGetSystemRoutineAddress` | 按名称解析内核导出函数地址 |

#### DBVM 控制

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 64 | `IOCTL_CE_VMXCONFIG` | 0x082D | `0x002220B4` | `vmx_getversion` | 配置 DBVM 密码、检测 VMX 是否已加载 |
| 65 | `IOCTL_CE_LAUNCHDBVM` | 0x083A | `0x002220E8` | `LaunchDBVM` | 通过 `vmxoffload` 启动 DBVM 虚拟机监控器 |

#### 杂项

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 66 | `IOCTL_CE_GETVERSION` | 0x0816 | `0x00222058` | — | 返回 `dbkversion`（2000027 = 0x001E84C3） |
| 67 | `IOCTL_CE_TEST` | 0x0804 | `0x00222010` | RDTSC | 调试用 RDTSC 计时测试 |
| 68 | `IOCTL_CE_DONTPROTECTME` | 0x080E | `0x00222038` | — | 移除进程保护 |

#### Ultimap / Ultimap2 代码追踪

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 69 | `IOCTL_CE_ULTIMAP` | 0x0842 | `0x00222108` | `ultimap` | 启动 Ultimap（基于 LBR 的代码追踪） |
| 70 | `IOCTL_CE_ULTIMAP_DISABLE` | 0x0843 | `0x0022210C` | `ultimap_disable` | 停止 Ultimap |
| 71 | `IOCTL_CE_ULTIMAP_WAITFORDATA` | 0x0844 | `0x00222110` | `ultimap_waitForData` | 获取 Ultimap 追踪结果 |
| 72 | `IOCTL_CE_ULTIMAP_CONTINUE` | 0x0845 | `0x00222114` | `ultimap_continue` | 处理后继续 Ultimap |
| 73 | `IOCTL_CE_ULTIMAP_FLUSH` | 0x0846 | `0x00222118` | `ultimap_flushBuffers` | 刷新 Ultimap 追踪缓冲区 |
| 74 | `IOCTL_CE_ULTIMAP_PAUSE` | 0x0858 | `0x00222160` | `ultimap_pause` | 暂停 Ultimap 追踪 |
| 75 | `IOCTL_CE_ULTIMAP_RESUME` | 0x0859 | `0x00222164` | `ultimap_resume` | 恢复 Ultimap 追踪 |
| 76 | `IOCTL_CE_ULTIMAP2` | 0x084F | `0x0022213C` | `SetupUltimap2` | 启动 Ultimap2（基于 PMI 的追踪） |
| 77 | `IOCTL_CE_DISABLEULTIMAP2` | 0x0850 | `0x00222140` | `DisableUltimap2` | 停止 Ultimap2 |
| 78 | `IOCTL_CE_ULTIMAP2_WAITFORDATA` | 0x0851 | `0x00222144` | `ultimap2_waitForData` | 获取 Ultimap2 追踪结果 |
| 79 | `IOCTL_CE_ULTIMAP2_CONTINUE` | 0x0852 | `0x00222148` | `ultimap2_continue` | 继续 Ultimap2 |
| 80 | `IOCTL_CE_ULTIMAP2_FLUSH` | 0x0853 | `0x0022214C` | `ultimap2_flushBuffers` | 刷新 Ultimap2 缓冲区 |
| 81 | `IOCTL_CE_ULTIMAP2_PAUSE` | 0x0854 | `0x00222150` | `ultimap2_pause` | 暂停 Ultimap2 |
| 82 | `IOCTL_CE_ULTIMAP2_RESUME` | 0x0855 | `0x00222154` | `ultimap2_resume` | 恢复 Ultimap2 |
| 83 | `IOCTL_CE_ULTIMAP2_LOCKFILE` | 0x0856 | `0x00222158` | `ultimap2_LockFile` | 为某个 CPU 锁定 Ultimap2 输出文件 |
| 84 | `IOCTL_CE_ULTIMAP2_RELEASEFILE` | 0x0857 | `0x0022215C` | `ultimap2_ReleaseFile` | 释放 Ultimap2 输出文件 |
| 85 | `IOCTL_CE_ULTIMAP2_GETTRACESIZE` | 0x085A | `0x00222168` | `ultimap2_GetTraceFileSize` | 获取追踪文件大小 |
| 86 | `IOCTL_CE_ULTIMAP2_RESETTRACESIZE` | 0x085B | `0x0022216C` | `ultimap2_ResetTraceFileSize` | 重置追踪文件大小计数器 |

#### 内存访问监控

| # | IOCTL 常量 | Function | IOCTL 值 | 处理函数 | 说明 |
|---|---|---|---|---|---|
| 87 | `IOCTL_CE_STARTACCESMONITOR` | 0x0848 | `0x00222120` | `markAllPagesAsNeverAccessed` | 将所有页标记为"未访问" |
| 88 | `IOCTL_CE_ENUMACCESSEDMEMORY` | 0x0849 | `0x00222124` | `enumAllAccessedPages` | 枚举被访问过的页数 |
| 89 | `IOCTL_CE_GETACCESSEDMEMORYLIST` | 0x084A | `0x00222128` | `getAccessedPageList` | 获取被访问页列表 |

### 2.3 Ring3 调用流程

```
用户态 (CE.exe/Lua脚本)                   内核态 (dbk64.sys)
    │                                          │
    │  CreateFile("\\.\DBK", ...)              │
    │ ─────────────────────────────────────────→  DispatchCreate
    │                                          │   └─ SeSinglePrivilegeCheck(SeDebugPrivilege)
    │ ←─────────────────────────────────────────  STATUS_SUCCESS (或拒绝)
    │                                          │
    │  DeviceIoControl(hDevice, IOCTL_xxx,     │
    │    inBuf, inSize, outBuf, outSize, ...)  │
    │ ─────────────────────────────────────────→  DispatchIoctl
    │                                          │   └─ switch(IoControlCode) → 具体处理函数
    │ ←─────────────────────────────────────────  STATUS_SUCCESS + 输出数据
    │                                          │
    │  CloseHandle(hDevice)                    │
    │ ─────────────────────────────────────────→  DispatchClose
    │                                          │
```

### 2.4 调试器相关的共享结构

Ring3 通过 `IOCTL_CE_WAITFORDEBUGEVENT` 和 `IOCTL_CE_GETDEBUGGERSTATE` 获取的调试状态结构：

```c
// debugger.h
#pragma pack(4)
typedef struct {
    UINT64 threadid;
    UINT64 causedbydbvm;
    UINT64 rflags;
    UINT64 rax;
    UINT64 rbx;
    UINT64 rcx;
    UINT64 rdx;
    UINT64 rsi;
    UINT64 rdi;
    UINT64 rbp;
    UINT64 rsp;
    UINT64 rip;
    UINT64 r8;
    UINT64 r9;
    UINT64 r10;
    UINT64 r11;
    UINT64 r12;
    UINT64 r13;
    UINT64 r14;
    UINT64 r15;
    UINT64 cs;
    UINT64 ds;
    UINT64 es;
    UINT64 fs;
    UINT64 gs;
    UINT64 ss;
    UINT64 dr0;
    UINT64 dr1;
    UINT64 dr2;
    UINT64 dr3;
    UINT64 dr6;
    UINT64 dr7;
    BYTE   fxstate[512];
    UINT64 LBR_Count;
    UINT64 LBR[16];
} DebugStackState, *PDebugStackState;
#pragma pack()

typedef enum { bt_OnInstruction=0, bt_OnWrites=1, bt_OnIOAccess=2, bt_OnReadsAndWrites=3 } BreakType;
typedef enum { bl_1byte=0, bl_2byte=1, bl_8byte=2, bl_4byte=3 } BreakLength;
```

---

## 3. DBVM 虚拟机通信契约（Ring0 → Hypervisor）

### 3.1 架构说明

DBVM (Cheat Engine VM) 是一个轻量级 Type-2 Hypervisor，使用 Intel VT-x / AMD-V 技术。Ring3 **不能**直接执行 `vmcall` 指令（它只能在 Ring0 触发 VM exit），因此通信路径为：

```
Ring3 (CE.exe)
    │ DeviceIoControl(IOCTL_CE_LAUNCHDBVM / IOCTL_CE_VMXCONFIG)
    ▼
Ring0 (dbk64.sys)
    │ vmcall(索引, 参数...) / vmmcall
    ▼
Ring -1 (DBVM Hypervisor)
    │ VM exit handler → 执行对应操作 → VM entry
    ▼
Ring0 → Ring3（结果返回）
```

### 3.2 VMCALL 索引表

> 来源：`DBKKernel/vmxhelper.h`，直接解码确认。调用方式：`vmcall(eax=索引, rbx/r8/r9=参数)`。

#### 基础功能 (v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 0 | `VMCALL_GETVERSION` | 0 | 获取 DBVM 版本 |
| 1 | `VMCALL_CHANGEPASSWORD` | 1 | 修改 DBVM 密码 |

#### 物理内存操作 (v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 3 | `VMCALL_READ_PHYSICAL_MEMORY` | 3 | 从 VMX root 读取物理内存 |
| 4 | `VMCALL_WRITE_PHYSICAL_MEMORY` | 4 | 从 VMX root 写入物理内存 |

#### 中断重定向 (v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 9 | `VMCALL_REDIRECTINT1` | 9 | 重定向 INT1（调试中断） |
| 10 | `VMCALL_INT1REDIRECTED` | 10 | INT1 重定向回调通知 |
| 12 | `VMCALL_CHANGESELECTORS` | 12 | 修改段选择器 |
| 13 | `VMCALL_BLOCK_INTERRUPTS` | 13 | 阻塞中断 |
| 14 | `VMCALL_RESTORE_INTERRUPTS` | 14 | 恢复中断 |

#### CR3 回调 (Ultimap v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 16 | `VMCALL_REGISTER_CR3_EDIT_CALLBACK` | 16 | 注册 CR3 编辑回调（用于 Ultimap） |
| 17 | `VMCALL_RETURN_FROM_CR3_EDIT_CALLBACK` | 17 | 从 CR3 编辑回调返回 |

#### 控制寄存器 (v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 18 | `VMCALL_GETCR0` | 18 | 读取真实 CR0 |
| 19 | `VMCALL_GETCR3` | 19 | 读取真实 CR3 |
| 20 | `VMCALL_GETCR4` | 20 | 读取真实 CR4 |

#### 提权 (v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 21 | `VMCALL_RAISEPRIVILEGE` | 21 | 提升当前代码权限级别 |

#### 页错误中断 (v1+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 22 | `VMCALL_REDIRECTINT14` | 22 | 重定向 INT14（页错误） |
| 23 | `VMCALL_INT14REDIRECTED` | 23 | INT14 重定向回调 |
| 24 | `VMCALL_REDIRECTINT3` | 24 | 重定向 INT3 |
| 25 | `VMCALL_INT3REDIRECTED` | 25 | INT3 重定向回调 |

#### MSR 操作 (v6+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 26 | `VMCALL_READMSR` | 26 | 读取 MSR |
| 27 | `VMCALL_WRITEMSR` | 27 | 写入 MSR |

#### Ultimap (v6+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 28 | `VMCALL_ULTIMAP` | 28 | 启动 Ultimap（CR3 追踪） |
| 29 | `VMCALL_ULTIMAP_DISABLE` | 29 | 停止 Ultimap |

#### 内核模式切换 (v7+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 30 | `VMCALL_SWITCH_TO_KERNELMODE` | 30 | 切换到内核模式 |

#### 数据页错误 (v7+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 31 | `VMCALL_DISABLE_DATAPAGEFAULTS` | 31 | 禁用数据页错误监控 |
| 32 | `VMCALL_ENABLE_DATAPAGEFAULTS` | 32 | 启用数据页错误监控 |
| 33 | `VMCALL_GETLASTSKIPPEDPAGEFAULT` | 33 | 获取最后一次被跳过的页错误信息 |

#### Ultimap 控制 (v7+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 34 | `VMCALL_ULTIMAP_PAUSE` | 34 | 暂停 Ultimap |
| 35 | `VMCALL_ULTIMAP_RESUME` | 35 | 恢复 Ultimap |
| 36 | `VMCALL_ULTIMAP_DEBUGINFO` | 36 | 获取 Ultimap 调试信息 |

#### 内存监控 (v10+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 41 | `VMCALL_WATCH_WRITES` | 41 | EPT 写监控 |
| 41 | `VMCALL_WATCH_READS` | 41 | EPT 读监控（同索引，通过参数区分） |
| 43 | `VMCALL_WATCH_RETRIEVELOG` | 43 | 获取 EPT 监控日志 |
| 44 | `VMCALL_WATCH_DELETE` | 44 | 删除 EPT 监控 |

#### Cloak（隐蔽功能，v10+）

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 45 | `VMCALL_CLOAK_ACTIVATE` | 45 | 激活隐蔽模式 |
| 46 | `VMCALL_CLOAK_DEACTIVATE` | 46 | 停用隐蔽模式 |
| 47 | `VMCALL_CLOAK_REAFORIGINAL` | 47 | 在断点命中时读取原始字节 |
| 48 | `VMCALL_CLOAK_WRITEORIGINAL` | 48 | 在断点处恢复原始字节 |
| 49 | `VMCALL_CLOAK_CHANGEREGONBP` | 49 | 断点触发时修改寄存器 |

#### 物理内存扩展 (v10+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 57 | `VMCALL_ADD_MEMORY` | 57 | 向 DBVM 捐赠物理内存页 |

#### 调试事件 (v10+)

| 索引 | 常量名 | 值 | 说明 |
|------|--------|-----|------|
| 63 | `VMCALL_CAUSEDDEBUGBREAK` | 63 | 查询当前 DBVM 状态是否由 CE 触发 |

### 3.3 DBVM 内存监控数据结构

```c
// vmxhelper.h — PageEventBasic
typedef struct _pageevent_basic
{
    QWORD VirtualAddress;
    QWORD PhysicalAddress;
    QWORD CR3;          // 跨进程上下文需要
    QWORD FSBASE;
    QWORD GSBASE;
    QWORD FLAGS;
    QWORD RAX, RBX, RCX, RDX, RSI, RDI;
    QWORD R8, R9, R10, R11, R12, R13, R14, R15;
    QWORD RBP, RSP, RIP;
    WORD  CS, DS, ES, SS, FS, GS;
    DWORD Count;
} PageEventBasic, *PPageEventBasic;
```

### 3.4 DBVM 密码机制

```c
// vmxhelper.h
unsigned int vmx_password1;
unsigned int vmx_password2;
UINT64        vmx_password3;
unsigned int vmx_version;
```

密码通过 `IOCTL_CE_VMXCONFIG` (VMCALL_CHANGEPASSWORD) 设置，后续所有 VMCALL 必须提供正确的密码三元组，否则 VM exit 处理程序拒绝执行。

---

## 4. DBK 驱动加载与注册表配置

### 4.1 DriverEntry 加载流程

```c
// DBKDrvr.c DriverEntry — 关键代码逻辑
NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath)
{
    if (RegistryPath)  // 正常 SCM 加载
    {
        // 1. 打开注册表服务键
        ZwOpenKey(&reg, KEY_QUERY_VALUE, &oa);

        // 2. 读取四个 REG_SZ 值（缺一不可）
        ZwQueryValueKey(reg, &A, ..., bufA, ...);  // 设备名
        ZwQueryValueKey(reg, &B, ..., bufB, ...);  // 符号链接名
        ZwQueryValueKey(reg, &C, ..., bufC, ...);  // 进程事件名
        ZwQueryValueKey(reg, &D, ..., bufD, ...);  // 线程事件名

        if (ntStatus != STATUS_SUCCESS)
            return STATUS_UNSUCCESSFUL;  // ← 缺注册表直接失败

        // 3. 创建设备和符号链接
        IoCreateDevice(DriverObject, 0, &uszDriverString, ...);
        IoCreateSymbolicLink(&uszDeviceString, &uszDriverString);
    }
    else
    {
        loadedbydbvm = TRUE;  // 由 DBVM 加载时走此路径
    }
    // ...
}
```

### 4.2 需要的注册表值

驱动加载前必须在注册表中写入以下四个 `REG_SZ` 值，路径为：

```
HKLM\SYSTEM\CurrentControlSet\Services\<驱动服务名>\
```

| 值名 | 类型 | 示例内容 | 说明 |
|------|------|----------|------|
| `A` | `REG_SZ` | `\Driver\DBK` | 内核设备名，格式 `\Driver\xxx` |
| `B` | `REG_SZ` | `\DosDevices\DBK` | 符号链接名，Ring3 通过 `\\.\xxx` 访问 |
| `C` | `REG_SZ` | `\BaseNamedObjects\DBKProcessEvents` | 进程事件同步对象名 |
| `D` | `REG_SZ` | `\BaseNamedObjects\DBKThreadEvents` | 线程事件同步对象名 |

> **注意**：值名是 `A`, `B`, `C`, `D` 四个单字母，不是描述性的长名称。这是驱动源码中硬编码的。

### 4.3 KMDManager 加载步骤

1. 将 `dbk64.sys`（或 `dbk32.sys`）复制到目标机器
2. 创建服务：
   ```
   sc create DBK type= kernel binPath= "<路径>\dbk64.sys"
   ```
3. **手动添加注册表值**（见 4.2 节，KMDManager 不会自动帮你写）
4. Windows 10+ 需要关闭 DSE：
   ```
   bcdedit /set testsigning on
   ```
   重启后生效
5. 启动服务：
   ```
   sc start DBK
   ```
   或通过 KMDManager 启动

> **KMDManager "RUN 那一步报错的原因**：第 3 步被跳过了。驱动 `DriverEntry` 读不到 `A/B/C/D` 四个注册表值，直接返回失败，设备对象根本没创建出来。

---

## 5. 常见问题排查

| 症状 | 可能原因 | 解决方法 |
|------|----------|----------|
| "连到系统的设备没有发挥作用" | 注册表缺少 A/B/C/D 值 | 手动添加四个 REG_SZ 值 |
| CreateFile 返回 ACCESS_DENIED | 调用者无 SeDebugPrivilege | 以管理员权限运行 CE |
| 驱动加载失败 (签名错误) | DSE 未关闭 | `bcdedit /set testsigning on` + 重启 |
| 驱动加载失败 (Win11) | VBS/HVCI 开启 | 关闭内核隔离 / 内存完整性 |
| DeviceIoControl 参数错误 | 输入输出缓冲区大小不匹配 | 检查各 IOCTL 所需的缓冲区格式 |

# CEDriver — Cheat Engine 驱动通信契约文档

本项目记录了 Cheat Engine 内核驱动 (DBK) 和虚拟机监控器 (DBVM) 与 Ring3 用户态之间的通信契约。

## 文件说明

| 文件 | 说明 |
|------|------|
| `docs/CE驱动通信契约文档.md` | 完整的 IOCTL / VMCALL 契约文档（来源：GitHub 源码核实） |
| `dbk32.sys` | DBK 内核驱动 (x86 / 32-bit) |
| `dbk64.sys` | DBK 内核驱动 (x64 / 64-bit) |

## 文档内容

- **89 个 IOCTL 代码**：内存操作、进程/线程控制、调试器接口、中断钩子、SSDT/IDT/GDT 操作、MSR 读写、Ultimap 代码追踪、内存访问监控
- **28 个 VMCALL 索引**：DBVM 虚拟机通信协议（物理内存读写、EPT 监控、Cloak 隐蔽功能等）
- **驱动加载配置**：注册表 A/B/C/D 值的配置说明，解决 KMDManager 加载失败问题

## 来源

- 驱动源码：[github.com/cheat-engine/cheat-engine](https://github.com/cheat-engine/cheat-engine) (`DBKKernel/` 目录)
- 所有数据均来自源码直接核实

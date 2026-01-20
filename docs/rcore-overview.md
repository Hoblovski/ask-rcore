# rCore-OS 项目简介

## 🎯 核心定位
**rCore-OS** 是一个基于 **Rust 语言**的操作系统研究与教学项目集合，由清华大学主导开发。项目旨在用内存安全的 Rust 重新实现操作系统内核，同时提供完整的学习路径和可复用的系统组件。

## 📦 主要项目

### 1. **rCore** ⭐ 3.6k
- **定位**:  Rust 版本的清华 uCore OS，兼容 Linux
- **特点**: 
  - 类 Unix 单体内核架构
  - 支持多架构：x86_64、RISC-V、AArch64
  - 实现了完整的进程管理、内存管理、文件系统
  - 可运行真实 Linux 应用程序
- **适用场景**: 学习传统单体内核设计、理解 Linux 内核机制

### 2. **zCore** ⭐ 1.8k
- **定位**: 用 Rust 重新实现 Google Fuchsia 的 Zircon 微内核
- **特点**:
  - 微内核架构，提供 Zircon 和 Linux 双模式兼容
  - 支持 LibOS 模式（用户态运行）和 Bare-metal 模式
  - 支持多硬件平台：QEMU、全志哪吒、赛昉星光等
  - 高度模块化设计
- **适用场景**: 学习微内核架构、探索现代 OS 设计理念

### 3. **rCore-Tutorial** ⭐ 141
- **定位**: rCore 的分步教学版本（第二版，已不再维护）
- **推荐**:  请使用 [rCore-Tutorial-v3](https://github.com/rcore-os/rCore-Tutorial-v3) 最新版
- **特点**:  从零开始逐步构建 OS，配套详细中文文档
- **适用场景**: OS 初学者入门，配合课程学习

## 🧩 核心组件库

rCore-OS 提供了大量可复用的 Rust OS 组件：

| 组件类别 | 代表仓库 | 说明 |
|---------|---------|------|
| **文件系统** | rcore-fs, ext2-rs | 平台无关的文件系统实现 |
| **内存分配器** | buddy_system_allocator, bitmap-allocator | Buddy 系统和位图分配器 |
| **硬件抽象** | riscv, aarch64, bcm2837 | 多架构底层访问库 |
| **设备驱动** | isomorphic_drivers, pci-rs | 内核态/用户态通用驱动框架 |
| **启动引导** | rboot | x86_64 UEFI 启动器 |
| **系统调用** | trapframe-rs | 跨架构陷阱帧处理 |
| **多线程** | rcore-thread | 裸机多核多线程支持 |

## 🎓 学习路径建议

1. **零基础入门**: 
   - 阅读 rCore-Tutorial-v3 教程文档
   - 跟随教程逐步实现 mini OS

2. **进阶学习**:
   - 研究 rCore 源码，理解完整内核实现
   - 对比 rCore（单体）与 zCore（微内核）的架构差异

3. **实践开发**:
   - 使用 rCore 组件库构建自己的 OS 模块
   - 移植到不同硬件平台（树莓派、RISC-V 开发板等）

## 🛠️ 技术特色

- **内存安全**: 利用 Rust 所有权系统避免内存漏洞
- **跨平台**: 支持 x86、ARM、RISC-V 三大架构
- **实用性**: 可运行 busybox、libc 测试集等真实程序
- **教学友好**: 配套完整中文文档和课程资源
- **模块化**:  组件可独立使用，降低开发门槛

## 🔗 快速开始

```bash
# 克隆 zCore 并运行
git clone https://github.com/rcore-os/zCore --recursive
cd zCore
cargo qemu --arch riscv64

# 或从教程开始学习
git clone https://github.com/rcore-os/rCore-Tutorial-v3
```

## 📚 ��关资源

- **官方文档**: https://rcore-os.github.io/
- **课程资源**: 清华大学操作系统课程配套项目
- **社区**: GitHub Issues & Discussions

## 🌟 项目价值

- **学术**:  探索 Rust 在系统编程领域的可行性
- **教育**: 降低 OS 开发学习曲线
- **工程**: 提供生产级 Rust OS 组件库
- **安全**: 验证内存安全语言构建可靠系统的能力

---

**注**:  rcore-os 组织包含 30+ 仓库，这里仅列出核心项目。完整列表见 https://github.com/orgs/rcore-os/repositories

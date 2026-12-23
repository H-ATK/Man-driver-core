# AGENTS.md — Man-driver-core（驱动核心/HAL）

> ⏸️ **2026-12-23 16:50 HOLD（用户）：先整理所有计划清单与给 AI 的文档，各 AI 先只读核对清单；清单未改完，先不要开始干活。** 本仓本轮只读核对，不实现/不提交/不抢锁；等 Man 主仓 `HOLD.md`/`规划清单/Man计划总览-2026-12-23.md` 与 Lead 通知；服务器线已删（D108）、聚焦嵌入式+独立生态（D109）、Xtensa Tier3 规划；Gate-L NOT PASSED、1.0 未完成、无发布、P0 不 waiver、L2。


> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic。
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- HAL/驱动框架/抽象/测试 harness；无具体硬件；四驱动库之一。
- **阶段**：**post-Gate-E**；Gate-E 前只文档/契约，不写实现；当前只有 README/规划。

## 硬规则
1. `kind=driver-core`，`supported_modes` ⊆ {iso, embedded}；只由 driver 模式开发/构建/测试；不被 app/库模式直接链接；无 UI。
2. 四仓：core（本仓）、common（便携外设）、iso（ISO/Pure 系统驱动，含 Pure 专用）、embedded（嵌入式专用）；不复制、不混放；Pure 不再拥有驱动实现（只留宿主/DriverOps/系统集成/镜像）。BSP 不进库。
3. 顺序：core/mock → common P0 与 B0 可并行；不要求 common P0 全量；common/embedded 与 Pure 并行；iso 运行时 P1 在宿主后；B0 是 Pure S0/M1 交付、非 Gate-S 入口前置。
4. 安全：Volatile/Mmio/Cap/unsafe 审计/IRQ/DMA 所有权；不隐式分配/阻塞/线程；未经声明 Pure 接口不得进 common/embedded；iso 可用声明过的 Pure 接口。
5. 发布：D98 `.manpkg`（driver-core；静态链接 ISO/固件；不是 `.so`/文件夹；Releases/registry）；D99 全量验证/审计；DRV-OQ-06 打包/签名/ABI 待定；D95 相关接口仅规划（不写厂商烧录到 core）。
6. 契约/规划：`docs/driver-core-contract.md`、`docs/mock-harness-spec.md`、`docs/驱动库-开发规划清单.md`；GitHub `H-ATK/Man-driver-core`；只写本仓。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。


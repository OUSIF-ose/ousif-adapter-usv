# ousif-adapter-usv

> OUSIF 无人船（USV）适配器：水面无人设备接入（待共建）。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/ousif
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 设备适配器（无人船） |
| 责任 SIG | Adapter SIG |
| 许可 | Apache-2.0 |
| 站点状态 | 设备类型已纳入；无独立目录卡片，按待共建方向处理 |

## 与运行中台的对应

站点设备管理支持无人机、无人车、四足机器人、服务机器人、自动机场、无人船、固定传感器、边缘网关等类型。无人船当前可通过站点已标记「可运行」的通用通道接入：

- `ousif-http`：HTTPS JSON，遥测上报、指令拉取、两阶段回执
- `ousif-ws`：WSS JSON 长连接，复用同一消息契约与命令状态机
- `mqtt5`：MQTT 5.0 / TLS 桥，设备独立主题、持久化收件箱与指令账本

设备编码为 18 位（2 位类型 + 4 位厂商 + 12 位序列），厂商 SN 作为别名映射保留；传感器与网关需按主体用途核定编码大类。

## 共建路径

提交厂商接口版本、报文样例与测试水域条件，按协议转换工作台配置字段映射并发布不可变版本；完成本地安全停止与失联处置验证后再进入受控调度。

## 协议口径（V1.0 草案）

功能簇由命令、属性、事件三要素组成；能力 Level 1–3、数据保护 L0–L3 与一致性认证 L1–L4 分别声明。南向目标 Topic 为 `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`；18 位编码（2+4+12）是待标准会议共识的内部互联标识，厂商 SN 与法定识别码作为受控别名／引用。详见 `ousif-protocol-spec`。

## 成熟度与边界

站点联调环境为单节点参考实现，模拟设备与真实设备分别标记；登记身份不代表具备控制权限。真实设备须完成接口、固件、能力及安全验证证据登记。

## 参与共建

CLA/DCO 双轨；工具包 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip ，共建任务 https://152.136.39.242/ousif/#adapters 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Scope:** OUSIF unmanned surface vessel (USV) adapter; water-surface equipment onboarding is an open contribution area.

**Current state:** USV is included in the site device model but has no dedicated catalog card yet. Devices can onboard through the already runnable generic channels `ousif-http` (HTTPS JSON), `ousif-ws` (WSS JSON) and `mqtt5` (MQTT 5.0/TLS), sharing the same message contract and command state machine.
**Protocol baseline (revised blueprint):** capability clusters comprise commands, attributes and events; capability Level 1–3, data-protection L0–L3 and conformance-certification L1–L4 are declared separately. The target southbound topic is `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`. The 18-character code (2+4+12) is a candidate internal interconnection identifier subject to standards-meeting consensus; vendor serial numbers and statutory identifiers remain controlled aliases or references. See `ousif-protocol-spec`.
**How to contribute:** Submit vendor interface version, sample messages and test-water conditions; configure field mapping in the protocol workbench and publish an immutable version. Local safety-stop and link-loss handling must be verified before controlled dispatch.
**Maturity:** The site integration environment is a single-node reference implementation. Registered identity does not grant control permission; real devices require interface, firmware, capability and safety evidence.

**Contributing:** Issues and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md) and [ousif-docs/COMMUNITY.md](https://github.com/OUSIF-ose/ousif-docs/blob/main/COMMUNITY.md). Please label evidence as *implemented*, *simulated*, *pending integration* or *planned*; never present plans or simulations as certified results.

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).

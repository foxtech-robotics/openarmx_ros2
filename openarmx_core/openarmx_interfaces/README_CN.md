# openarmx_interfaces

[English](README.md) | 简体中文

**版本**：`V6.1`

> **完整技术详解**：全部 6 种消息、5 种服务与 1 种 Action 的逐字段 IDL 定义、枚举常量、国际单位制（SI）约定及 C++/Python/CLI 调用示例，请参阅 [REFERENCE_CN.md](REFERENCE_CN.md)（[English Reference](REFERENCE.md)）。

---

## 一、功能包简介

`openarmx_interfaces` 定义了 `openarmx_hardware`、`openarmx_controller`、`openarmx_bringup`、RViz 面板及二次开发客户端共用的全部 **ROS 2 自定义消息、服务与 Action 接口**（`rosidl_interface_packages`），适配 OpenArmX 7 轴机械臂（J1–J2 **OB04**、J3–J4 **OB03**、J5–J7 与 J8 夹爪 **OB00**）。

---

## 二、核心接口分类

- **7 轴实时关节控制消息（`msg/`）**：
  - `JointReference7`：模式无关的原子 `{position, velocity, acceleration}` 参考指令，携带 `joint_names`、`source_stamp`、`sequence`、`active` 与 `validity_timeout_s`。
  - `MitFullCommand7`：MIT 专家直控 5 参数 `{position, velocity, kp, kd, effort}` 指令（旁路内部 RNEA 前馈）。
  - `JointTrajectoryPoint7`、`MitJointCommand7`、`MitJointReference7`：配套/兼容 7 轴关节参考消息。
- **安全护栏与故障恢复接口**：
  - `TorqueGuardStatus`（msg）与 `TorqueGuardControl`（srv）：8 态实时力矩护栏状态与协调器握手协议（`HEARTBEAT`、`CLEANUP_CONFIRMED`、`RELEASE`、`LINKED_STOP`）。
  - `RecoverMotor`（srv）：人工确认的单电机清错再使能与全局控制重新布防。
  - `Watchdog`（srv）：读写 ORIBOT 电机 CAN 通信看门狗（`CAN_TIMEOUT`）。
- **电机底层参数服务**：
  - `MotorParameterDirectory`（srv）与 `MotorFilterParameter`（srv）：查询 J1–J7（`OB04`/`OB03`/`OB00`）白名单参数目录并执行 `READ` / `WRITE` / `SAVE`。
- **笛卡尔轨迹 Action**：
  - `FollowCartesianTrajectory`（action）：多航点笛卡尔轨迹执行，支持 `allow_partial_execution`、`completed_points` 与详细英文诊断返回。

---

## 三、快速编译与查看

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select openarmx_interfaces --parallel-workers 2 --event-handlers status-
source install/setup.bash

# 命令行查看全部接口与字段定义
ros2 interface list | grep openarmx_interfaces
ros2 interface show openarmx_interfaces/msg/JointReference7
ros2 interface show openarmx_interfaces/action/FollowCartesianTrajectory
```

逐字段完整定义与二次开发示例请参阅 [REFERENCE_CN.md](REFERENCE_CN.md)。

---

## 📞 联系我们

### FOXTECH

| 联系方式 | 信息 |
|---------|------|
| 📧 邮箱 | support1@foxtechrobot.com |
| 📱 电话 / WhatsApp | +86 186 9812 6104 |
| 📍 地址 | 天津市西青区・国家级自主创新示范区（华苑科技园） |
| 👤 联系人 | 张女士 |
| 🛒 获取 | [购买](https://store.foxtech.com/agility-a2-dual-arm-robotic-research-platform/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-dual-arm-robotic-research-platform-based-on-the-openarm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
# openarmx_control_core

[English](README.md) | 简体中文

**版本**：`V6.1`

> **完整技术详解**：`Dynamics` / `TorqueGuard` / `StopReference` 完整 C++ API、惯性张量半正定校验、零堆分配 RNEA 机制、8 态滞回保护与中位速度停稳算法及 13 项 GTest 详情，请参阅 [REFERENCE_CN.md](REFERENCE_CN.md)（[English Reference](REFERENCE.md)）。

---

## 一、功能包简介

`openarmx_control_core` 是 OpenArmX 的**共享无中间件依赖实时 C++17 核心算法库**（动态库 `libopenarmx_control_core.so` + 纯头文件安全核心），为 `openarmx_hardware` 与 `openarmx_forward_controller` 提供两项底层基础能力：

1. **`Dynamics`**：面向 7 轴机械臂（J1–J2 **OB04**、J3–J4 **OB03**、J5–J7 **OB00**）的零堆分配 Pinocchio RNEA 逆动力学计算与 URDF 关节限位解析。
2. **`TorqueGuard` 与 `StopReference`**：固定尺寸、确定性力矩过载检测、中位速度停稳判定、受限加速度制动参考生成及不可恢复故障锁存状态机。

---

## 二、核心特性

- **实时零堆分配 RNEA**：`src/dynamics.cpp` 启用 `-DEIGEN_RUNTIME_NO_MALLOC` 与 `-UNDEBUG` 编译，在运行期严格保证 250 Hz `Dynamics::compute()` 无动态内存分配。
- **URDF 惯性完整性校验**：配置期验证各连杆质量有限非负且 3×3 惯性张量半正定（最小特征值 `>= -1e-10`），拦截异常物理参数。
- **纯 C++17 零框架依赖**：`torque_guard.hpp` 不依赖 ROS、Qt 或 SocketCAN，由调用方传入单调时钟，便于跨层复用与离线确定性回归测试。
- **故障闭锁 8 态力矩保护**：实现逐轴滞回触发（`90%` 持续 `0.10 s`）与恢复（`85%` 持续 `1.0 s`）、32 样本中位速度及位置跨度停稳判定，以及保留首发根因的不可恢复 `Locked` 锁存。

---

## 三、架构与组成

- **共享库（`libopenarmx_control_core.so`）**：通过 PIMPL 封装导出 `openarmx_control_core::Dynamics`（`include/openarmx_control_core/dynamics.hpp`、`src/dynamics.cpp`），链接 `Eigen3` 与 `pinocchio`。
- **纯头文件保护核心（`include/openarmx_control_core/torque_guard.hpp`）**：导出 `GuardState`、`GuardReason`、`GuardConfig`、`GuardSample`、`TorqueGuard` 与 `StopReference`。

---

## 四、快速编译与集成

### 4.1 编译与单元测试

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-select openarmx_control_core \
  --parallel-workers 2 --event-handlers status- --cmake-args -DBUILD_TESTING=ON
ctest --test-dir build/openarmx_control_core --output-on-failure
```

### 4.2 CMake 链接示例

```cmake
find_package(openarmx_control_core REQUIRED)
target_link_libraries(my_controller openarmx_control_core::openarmx_control_core)
```

---

## 五、关键默认参数（`GuardConfig` 与 `StopReference`）

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `GuardConfig::limit` | `[120, 120, 60, 60, 14, 14, 14]` Nm | 7 轴峰值参考力矩（OB04 / OB03 / OB00） |
| `GuardConfig::trip` / `release` | `0.90` / `0.85` | 过载触发与恢复滞回比例（`0 < release < trip <= 1`） |
| `GuardConfig::trip_s` / `release_s` | `0.10` s / `1.0` s | 持续过载触发时长 / 低载恢复驻留时长 |
| `GuardConfig::feedback_s` / `heartbeat_s` | `0.05` s / `1.0` s | 反馈新鲜度上限与协调器心跳超时 |
| `GuardConfig::stopped_velocity` / `stop_s` | `0.02` rad/s / `1.0` s | 停稳中位速度阈值与制动超时上限 |
| `StopReference::amax` / `vmax` | `[2,2,2,2,3,3.5,3.5]` rad/s² / `[1×7]` rad/s | 保护制动阶段的最大减速度与速度上限 |

完整 C++ 接口定义、状态机转移逻辑与全部 13 项 GTest 详情，请参阅 [REFERENCE_CN.md](REFERENCE_CN.md)。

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
# openarmx_preview_bringup

## Package Overview

`openarmx_preview_bringup` is an independent wrapper bringup package used to launch our robot joint control plugin for easier user operation.

When this package starts, it always launches RViz2 and preconfigures the following displays:

- `openarmx_joint_slider_panel/JointSliderPanel`
- `RobotModel` display from `/robot_description`

This package does **not** modify any existing bringup package, and can be integrated directly into existing systems for debugging, demos, and visualization validation.

## Simulation Mode (OpenArmX)

```bash
source install/setup.bash
ros2 launch openarmx_preview_bringup openarmx.bimanual.launch.py \
  control_mode:=mit \
  robot_controller:=forward_position_controller \
  use_fake_hardware:=true
```

## Real Robot Mode (OpenArm)

```bash
source install/setup.bash
ros2 launch openarmx_preview_bringup openarmx.bimanual.launch.py \
  control_mode:=mit \
  robot_controller:=forward_position_controller \
  use_fake_hardware:=false
```

The following alternative launch file names are also supported:

- `openarmx.preview.bimanual.launch.py`
- `openarm.preview.bimanual.launch.py`

## License

This work is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0).

Copyright (c) 2026 Chengdu Changshu Robot Co., Ltd.

For details, see [LICENSE_CN.md](LICENSE_CN.md) or visit: http://creativecommons.org/licenses/by-nc-sa/4.0/

## Author

- **Li QingRan**
- Company: Chengdu Changshu Robot Co., Ltd.

## Version

**Current Version**: 1.0.0

---

## Contact Us
### FOXTECH
| Contact | Information |
|---------|------|
| 📧 Email | support1@foxtechrobot.com |
| 📱 Phone / WhatsApp | +86 186 9812 6104 |
| 📍 Address | No.1 Plant, HIGHLAND Industrial Park, No.35 Cai Zhi Road, Xuefu Industrial Zone, Xiqing District, Tianjin,China. |
| 👤 Contact Person | Anni Zhang |
| 🛒 Get it | [Buy Now](https://store.foxtech.com/agility-a2-dual-arm-robotic-research-platform/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-dual-arm-robotic-research-platform-based-on-the-openarm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |

# VT-TacGripper-SDK

[English](README_EN.md) | 简体中文

VT-TacGripper（VT 视触觉夹爪）的 Python SDK。自带旧版与新版两套厂商运行库
（含 `libusb`/`libstdc++`），**零 pip 依赖**，wheel 安装后即可枚举适配器、配置电机、
标定夹爪并读写寄存器。旧版 `USB2CANFD` 与新版 `USB2CANFD-S` 会根据 USB 描述符
自动选择底层后端。

📖 **使用手册**：[在线文档](https://docs.vitai.site/docs/VT-TacGripper-sdk-usage) · [SDK 介绍](docs/01-introduction.md) · [使用指南](docs/02-usage.md) · [API 文档](docs/03-api.md) · [错误码](docs/04-errors.md)

## 支持环境

| 项目 | 支持范围 |
|---|---|
| Python | 3.10 / 3.12 |
| 系统 | Linux x86_64（Ubuntu 22.04 实测） |
| 适配器 | USB2CANFD（旧）/ USB2CANFD-S（新） |
| 夹爪 | VT-TacGripper-85-S / VT-TacGripper-85-L / VT-TacGripper-Slim |

## 安装

从 [Releases](https://github.com/ViTai-Tech/VT-TacGripper-SDK/releases) 下载与 Python 版本匹配的 wheel：

- Python 3.10：`vt_tacgripper_sdk-1.3.2-cp310-cp310-linux_x86_64.whl`
- Python 3.12：`vt_tacgripper_sdk-1.3.2-cp312-cp312-linux_x86_64.whl`

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install ./vt_tacgripper_sdk-1.3.2-cp310-cp310-linux_x86_64.whl
```

## 快速开始

```python
from VT_TacGripper import VTacGripper

gripper = VTacGripper("<适配器 SN>")
try:
    gripper.enable()  # 构造默认不使能；需要运动时显式使能
    gripper.open(block=True)
    gripper.close(block=True)
finally:
    gripper.disable()  # 想保持使能时省略这一行
    gripper.release()
```

首次使用需要先配置电机通信并标定；详见下面的工具说明。`release()` 不改变使能状态；需要失能请显式调用 `disable()`。

## 命令行工具

```bash
# 枚举 USB2CANFD 适配器
python -m VT_TacGripper.tools.list_devices

# 新电机首次配置（默认目标：CAN ID 0x01 / Master 0x11 / MIT / 5 Mbps）
python -m VT_TacGripper.tools.configure_motor --sn <SN>   # 自动比较；有差异才写入

# 自动标定开闭限位（默认重设零点、1% 安全边距、3.0 Nm 扫描力）
python -m VT_TacGripper.tools.calibrate --sn <SN> --product-model VT-TacGripper-85-S --config ./devices.json

# 同步开合演示；--blocking 为阻塞并发模式
python -m VT_TacGripper.tools.demo --config ./devices.json --blocking

# 诊断 / 手动示教
python -m VT_TacGripper.tools.diagnose --sn <SN>
python -m VT_TacGripper.tools.teach --sn <SN> --config ./devices.json
```

## 示例

`examples/` 目录：

| 文件 | 说明 |
|---|---|
| `config_edit.py` | 预览/修改一机一码配置映射 |
| `check_devices.py` | 枚举适配器，检查夹爪配置与运行状态 |
| `motion.py` | 创建夹爪实例执行开/合/移动/循环 |
| `motion_slip.py` | 夹爪运动 + 两路视触觉滑移状态（需 pyvitaisdk） |

先安装上面的 wheel，并把 `--config` 指向你的 `devices.json`：

```bash
python examples/check_devices.py --config ./devices.json
python examples/config_edit.py --sn <SN> --config ./devices.json
python examples/motion.py --sn <SN> --config ./devices.json --action cycle
python examples/motion_slip.py --sn <SN> --config ./devices.json
```

`motion_slip` 额外依赖 ViTai 视触觉传感器 SDK `pyvitaisdk`（不在本仓库 wheel 内）：
https://github.com/ViTai-Tech/ViTai-SDK-Release
请从该仓库 Releases 下载对应 wheel 安装后使用。

## 配置与权限

- 一机一码配置默认在 `~/.config/vitai-sdk/devices.json`，也可用
  `--config` 或环境变量 `VITAI_SDK_CONFIG` 指定；旧默认路径不会自动迁移，请用 `--config` 指向已有 `devices.json`。
- Linux 下若设备节点权限不足：

```bash
python -m VT_TacGripper.tools.install_udev --status
sudo -E python -m VT_TacGripper.tools.install_udev --install
```

## 已知限制

- 旧版 `USB2CANFD` 仍使用 `libdm_device.so` v1.1.0。该库的 `dmcan_device_close`
  在电机使用后可能崩溃；旧后端关闭适配器时只停通道/解绑回调，不调用该接口。
  因此旧版适配器**同一进程内 `close()` 后不能再次打开同一适配器**，需要重启进程。
- 新版 `USB2CANFD-S` 使用 `libdmcan.so` v2.1.0，关闭与重开已按新库验证；新版模块
  要求固件 `V2.0.0` 及以上。新版后端会在通道使能后自动接通模块支持的软件 120Ω
  终端电阻；若总线外部已可靠接有终端电阻，可设 `VITAI_SDK_CAN_TERMINATION=0` 关闭。
- 本页 wheel 为 Linux x86_64，同一 wheel 内含两套底层库；其他平台需单独构建。

## 反馈

欢迎在 GitHub Issues 反馈问题；请附上系统版本、Python 版本、适配器 SN 与复现步骤。

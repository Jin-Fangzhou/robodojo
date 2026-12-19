
适用范围为 Ubuntu x86_64、Isaac Sim 6.0.1、双 X5、单环境 `stack_bowls`。以下命令都在包含本文件的 **RoboDojo-Team 根目录**执行。交付包只含源码、配置和空目录，不含驱动、Python 环境、仿真资产、模型、密钥或实验数据。

安装的时候要注意电脑的NVIDIA 驱动和显卡版本，4090+580驱动下载isaac 5.1版本，4090+595驱动下载6.0.1版本，5090还没研究过，可以让gpt分析一下应该下载什么版本

## 1. 先把环境放对位置

```text
RoboDojo-Team/
├── README.md
├── RoboDojo-Async/    仿真源码、配置、依赖清单和启动脚本
├── env/
│   ├── python/
│   ├── sim/
│   ├── policy/
│   ├── IsaacLab/
│   ├── curobo/
│   ├── Assets/
│   ├── tools/
│   └── cache/
├── model/
│   └── adapter.py     初始为空，组员实现接口
└── result/            自动生成运行记录
```

**只往根目录的 `env/` 安装依赖。** `RoboDojo-Async/env/` 是仿真源码，请勿覆盖。Linux 区分大小写。若从 Git 克隆后缺少空目录，执行以下命令补齐。已有适配器不会被清空。

```bash
mkdir -p env/{python,sim,policy,IsaacLab,curobo,Assets,tools,cache} model result
test -e model/adapter.py || touch model/adapter.py
```

| 目录 | 应放内容 | 如何判定路径正确 |
|---|---|---|
| `env/python/` | Python 3.12 基础解释器，可用系统已有的 3.12 代替。系统启动脚本需 python3 ≥ 3.10 | 两个虚拟环境都能独立运行 |
| `env/sim/` | 仿真专用 Python 3.12 虚拟环境。安装 Isaac Sim 6.0.1（含扩展缓存）、PyTorch 2.11.0、Warp 1.13.0 等 | `env/sim/bin/python` 能读到 isaacsim 6.0.1.0 |
| `env/policy/` | 策略专用虚拟环境。安装通信、图像处理、模型推理或 API SDK 依赖 | `env/policy/bin/python` 能导入自己的模型及其依赖 |
| `env/IsaacLab/` | [Isaac Lab](https://github.com/isaac-sim/IsaacLab) 的 3.0.0-beta2.patch1 源码 | 直接包含 `source/isaaclab/`、`apps/isaaclab.python.kit` 和 `VERSION` |
| `env/curobo/` | 末端位姿模式 ee 需要的 [cuRobo 源码](https://github.com/yuechen0614/curobo/tree/d17b54ce32cba095c0b000c4c58777075d11de0e)。joint 离线测试可留空 | `env/curobo/curobo/` 下有 Python 包，仿真环境中有 cuda-core |
| `env/Assets/` | [RoboDojo 数据集](https://huggingface.co/datasets/RoboDojo-Benchmark/RoboDojo) 中的仿真资产、机器人和评测布局 | 直接包含 `Background/`、`Eval_Layout/`、`Material/`、`Object/`、`Robots/`、`Room/`、`Sensor/` |
| `env/tools/` | FFmpeg 和可选的 uv 等工具 | `env/tools/bin/ffmpeg` 可执行，或系统 PATH 能找到 ffmpeg |
| `env/cache/` | Kit、CUDA、Warp 等运行缓存 | 第一次运行前留空，确保可写 |

当前任务至少需要以下两个文件以及布局引用的物体、材质和房间等资源。不要额外嵌套一层 Assets。

```text
env/Assets/Robots/x5/ARX.usd
env/Assets/Eval_Layout/RoboDojo/arx_x5/0/stack_bowls_0.json
```

## 2. 准备依赖

已测机器为 Ubuntu 22.04、RTX 4090、驱动 595.80、Vulkan 无头渲染。租卡时确认容器能使用 NVIDIA 图形设备和 RTX 光追。宿主机驱动、Vulkan、系统库及许可需提前准备。见 [NVIDIA 系统要求](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/installation/requirements.html) 和 [Python 安装说明](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/installation/install_python.html)。

从空目录开始时，可用以下命令建立两个环境。若解释器装在 env/python 下，把 python3.12 换成实际路径。已有环境请先核对路径和依赖，不要盲目重装。虚拟环境应在本机创建，直接搬运可能导致绝对路径失效。

```bash
python3.12 -m venv env/sim
python3.12 -m venv env/policy
env/sim/bin/python -m pip install --upgrade pip
env/sim/bin/python -m pip install --extra-index-url https://pypi.nvidia.com \
  "isaacsim[all,extscache]==6.0.1.0" -r RoboDojo-Async/simulation-6.0.1.lock.txt
env/policy/bin/python -m pip install -r RoboDojo-Async/policy-6.0.1.lock.txt
env/sim/bin/python -m pip check
env/policy/bin/python -m pip check
```

两份清单来自已运行环境的版本快照。以上是安装参考，不能代替 Isaac Lab、cuRobo 源码和场景资源准备。大文件下载和特定版本软件包的可用性取决于网络和软件源。仅在 env/policy 下 安装自己的模型依赖。

## 3. 先测环境，再接模型

```bash
bash RoboDojo-Async/run.sh check
bash RoboDojo-Async/run.sh test
```

`check` 检查解释器、版本及关键路径，`test` 在本机运行调度和 WebSocket 测试，不需要 GPU 推理服务。两者都不验证实际 RTX 渲染。

阅读并接受 NVIDIA 许可后，在当前终端执行以下命令。尚未接受时不要设置该变量。

```bash
export OMNI_KIT_ACCEPT_EULA=YES
bash RoboDojo-Async/run.sh smoke
```

`smoke` 使用本地延迟 2 秒的策略跑 40 步，检查三路相机、动作执行和推理期间的物理推进。此时 adapter.py 可以为空。成功后查看 `result/<运行编号>/verified.json`。不调用付费模型，也不要求完成叠碗。

## 4. 唯一的模型入口

在 `model/adapter.py` 实现无参数函数 `create_model()`，返回一个支持下列方法的对象。模型权重和额外模块放在 `model/`，可用 `Path(__file__).resolve().parent` 定位。不要依赖当前工作目录。API 密钥只从运行环境读取，适配器自行限制请求次数和费用。

| 方法 | 约定 |
|---|---|
| `reset()` | 每回合清理状态和历史 |
| `update_obs(obs)` | 接收最新观测，处理三路 RGB、机器人状态和任务指令 |
| `get_action()` | 返回非空动作列表，每个元素是一个控制步的绝对动作字典 |

以下仅示范接口和字段，返回保持姿态动作。正式评测需替换为真实推理及坐标转换。

```python
import numpy as np

class Adapter:
    def reset(self):
        self.state = None

    def update_obs(self, obs):
        self.state = obs["state"]
        self.images = [obs["vision"][k]["color"] for k in
                       ("cam_head", "cam_left_wrist", "cam_right_wrist")]

    def get_action(self):
        keys = ("left_arm_joint_state", "left_ee_joint_state",
                "right_arm_joint_state", "right_ee_joint_state")
        return [{k: np.asarray(self.state[k], dtype=np.float32).copy()
                 for k in keys} for _ in range(5)]

def create_model():
    return Adapter()
```

在 `RoboDojo-Async/config.json` 里设置参数：

- `isaac_version` 固定为 `6.0.1`。默认 `gpu=0`，对应可见 GPU 编号。
- `action_type=joint` 时，每臂的 arm_joint_state 为 6 维，ee_joint_state 为 1 维。实际键名加 left_ 或 right_ 前缀。
- `action_type=ee` 时，将两侧的 arm_joint_state 替换成 ee_pose，每侧 7 维位置与四元数，保留 1 维夹爪。模型方需确认世界坐标、姿态顺序、单位和夹爪定义。
- `prefix=5` 表示每批最多执行前 5 行。`prefetch=2` 表示队列剩 2 行时提前请求下一批。取值满足 `0 <= prefetch < prefix`。改为 0 可关闭提前预取。

```bash
bash RoboDojo-Async/run.sh run
```

正式运行需要非空适配器，可能产生多次真实 API 调用。结果保存在 `result/<运行编号>/`。查看 `simulation.log` 排错，`async_*.json` 查看请求和动作时间，`_result.json` 查看任务得分，三路 MP4 用于回放。异步调度通过与任务成功分别判定。

只公开交付源码、说明和空模板。不要提交已安装的环境、密钥、权重或测试结果。

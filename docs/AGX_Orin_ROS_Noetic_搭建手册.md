# WHEELTEC 小车 × Jetson AGX Orin（JP 5.1.5）× ROS Noetic 搭建手册

> **适用场景**：轮趣官方 ROS 运动底盘（STM32 + CH9102）+ 自己刷机的 Jetson AGX Orin（JetPack 5.1.5）+ 轮趣标准传感器。
> **对应官方教程**：《ROS 导航机器人搭建教程》第 4 章「非轮趣 ROS 主控镜像」（4.1 安装 ROS → 4.2 装依赖编译 → 4.3 特殊包配置 → 4.4 功能包说明），本手册把其中 Melodic 时代的内容全部翻译为 **Noetic / Ubuntu 20.04 / aarch64** 环境，并补齐教程省略的细节。
> **用法**：按阶段推进，每阶段末尾有 ✅ 验证点，**不通过不要进下一阶段**。文末附「给 AI 的上下文卡片」，遇到问题时可直接连同卡片一起发给 AI。

---

## 1. 环境事实（已确认，后续所有步骤以此为前提）

| 项 | 值 |
|---|---|
| 主控 | Jetson AGX Orin 开发套件 64GB（模块 p3701-0005，载板 p3737） |
| 系统 | JetPack 5.1.5 / L4T R35.x / Ubuntu 20.04.6（aarch64） |
| 预装 | CUDA 11.4 / TensorRT 8.5.x / Python 3.8（后续 TRT 部署用得上） |
| 目标 ROS | **ROS1 Noetic**（Ubuntu 20.04 唯一对应的 ROS1） |
| 底盘 | 轮趣 STM32 控制板，经 CH9102 USB 串口与主控通信 |
| 串口号约定 | STM32 底盘 = **0002**，雷达 = **0001**，语音 = 0004，惯导 = 0003（官方教程 2.2 节） |
| 网络 | PC(Windows) 与车接同一路由器，网段 192.168.9.x |
| 登录 | 用户名建议 `wheeltec`（原因见阶段 0），密码自定 |

**总路线**：刷机验收 → 系统基础 → 装 Noetic → 源码就位 → 装依赖 → 编译 → udev 串口 → 架空试车 → 进阶功能 → 多机通信 → 上车固定。

---

## 阶段 0：刷机结果验收 + 两个关键决定

### 0.1 验收刷机（SDK Manager 烧完 JP 5.1.5 后）

```bash
cat /etc/nv_tegra_release      # 期望：R35 (release), REVISION: 5.x
free -h                        # 期望：Mem ≈ 62G（64GB 版）
df -h /                        # 看根分区剩余空间（装 desktop-full 需要 ≥ 25G）
sudo nvpmodel -q               # 查看当前功耗模式
sudo jetson_release 2>/dev/null || true   # 装了 jtop 才有，没有就跳过
```

### 0.2 关键决定一：用户名尽量叫 `wheeltec`

店家源码里**部分文件把路径写死为 `/home/wheeltec/...`**（官方教程 4.3⑩ 的 darknet_ros 修复方案就是直接 `set(cv_bridge_DIR "/home/wheeltec/cv_bridge/...")`）。
- 还没刷机 / 可重刷：SDK Manager 烧录时用户名直接填 `wheeltec`；
- 已经刷成别的名字：新建一个用户最省事：
  ```bash
  sudo adduser wheeltec
  sudo usermod -aG sudo,dialup,plugdev wheeltec   # dialup/plugdev 对串口和 udev 很重要
  ```

### 0.3 关键决定二：铁律（贯穿全程）

1. **不执行全局 `sudo apt upgrade`**，尤其不动 `nvidia-*`、`jetson-*`、`l4t-*` 相关包——L4T 是深度定制系统，升级有把驱动/系统搞挂的风险；
2. 只做 `sudo apt update` + 按需 `install`；
3. 每个改过的配置文件先 `.bak` 备份；
4. **底盘任何测试，车轮必须离地（架空）**，直到确认方向和急停可控。

### ✅ 阶段 0 验收
`nv_tegra_release` 显示 R35.x、内存 64G、有一个带 sudo 权限的 `wheeltec` 用户。

---

## 阶段 1：系统基础（换源 + 工具）

### 1.1 换 apt 源 —— ⚠️ Jetson 是 arm64，必须用 ubuntu-ports

网上 x86 的换源教程（archive.ubuntu.com）**抄了必炸**。Jetson 默认源是 `ports.ubuntu.com`，换成清华的 ubuntu-ports：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo tee /etc/apt/sources.list > /dev/null <<'EOF'
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal-security main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal-backports main restricted universe multiverse
EOF
sudo apt update
```

> 店家资料《相关功能包适配教程\0.ubuntu 安装源》里也有现成的源文件，可直接对照。

### 1.2 基础工具

```bash
sudo apt install -y git net-tools terminator chrony curl wget \
     build-essential cmake python3-pip python3-serial
sudo -H pip3 install -i https://pypi.tuna.tsinghua.edu.cn/simple --upgrade pip
```

### 1.3 SSH（默认已启用，确认即可）

```bash
systemctl status ssh --no-pager | head -3
ip addr | grep "inet "        # 记下 AGX 的 IP，例如 192.168.9.108
```

之后 PC 用 MobaXterm：`Session → SSH → Remote host=<AGX IP>，username=wheeltec`。

### ✅ 阶段 1 验收
`sudo apt update` 无报错；PC 能 `ssh wheeltec@<AGX IP>` 登录。

---

## 阶段 2：安装 ROS Noetic

### 2.1 添加 ROS 源（清华镜像）并安装

```bash
sudo sh -c 'echo "deb https://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu focal main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt update
# 磁盘富余（>25G）装 desktop-full；紧张就装 desktop，缺的包 rosdep 会补
sudo apt install -y ros-noetic-desktop-full
```

### 2.2 环境变量

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 2.3 rosdep（国内直接用 rosdepc，避免 init 超时）

```bash
sudo -H pip3 install -i https://pypi.tuna.tsinghua.edu.cn/simple rosdepc
sudo rosdepc init
rosdepc update
```

### 2.4 编译工具链

```bash
sudo apt install -y python3-catkin-tools python3-rosdep python3-rospkg python3-empy
```

### ✅ 阶段 2 验收

```bash
rosversion -d        # 期望输出：noetic
roscore              # 能启动 started core service [/rosout]，Ctrl+C 退出
```

---

## 阶段 3：店家源码就位

### 3.1 找对源码版本 —— 优先 Noetic 版

店家资料路径：【`1.WHEELTEC ROS 机器人通用资料\8.ROS 源码`】。轮趣对 Orin 系列提供了 **noetic 版源码**（官方教程 4.3⑩ 明确提到 "Orin 系列主控，noetic 版本" 的编译问题，说明有此版本）。

- ✅ 有 `noetic` 字样的源码包 → 直接用它（python3、cv_bridge 问题已修大半）；
- ❌ 只有 melodic 版 → 也能用，但阶段 5 要额外做 python2→3 批量修复（命令见 5.4）。

### 3.2 建工作空间并拷入源码

```bash
mkdir -p ~/wheeltec_robot/src
# 把店家源码包解压后，robot/src 下的所有功能包拷进去：
cp -r <解压路径>/robot/src/* ~/wheeltec_robot/src/
```

### 3.3 源码瘦身（强烈建议，把没买的/暂不用的包移出编译）

```bash
mkdir -p ~/wheeltec_disabled
cd ~/wheeltec_robot/src
# 按你实际没买的设备删减（以下示例）：
mv xf_mic_asr_offline ~/wheeltec_disabled/ 2>/dev/null    # 语音模块
mv zed* ~/wheeltec_disabled/ 2>/dev/null                  # zed 相机
mv realsense* ~/wheeltec_disabled/ 2>/dev/null            # realsense 相机
mv darknet_ros wheeltec_yolo_action ~/wheeltec_disabled/ 2>/dev/null  # 深度学习包（有 cv_bridge 特殊适配，见阶段 7，先用不着）
ls    # 确认核心包还在：turn_on_wheeltec_robot、雷达驱动（lslidar_*/ldlidar_*）、各 msgs 包
```

### ✅ 阶段 3 验收
`ls ~/wheeltec_robot/src` 能看到 `turn_on_wheeltec_robot` 和雷达驱动包。

---

## 阶段 4：安装依赖

### 4.1 rosdep 一键装（官方教程 4.2③）

> 注意：必须在**工作空间根目录**（含 src 的那层）执行，不是 src 里。

```bash
cd ~/wheeltec_robot
rosdepc install --from-paths src --ignore-src -r -y
```

### 4.2 教程 4.2④ 清单的 Noetic 翻译版（整块执行）

> 官方教程写的是 `ros-melodic-*`，Noetic 下一律换 `ros-noetic-*`；`python-sklearn` 在 Noetic 下是 `python3-sklearn`。

```bash
sudo apt install -y \
  ros-noetic-serial ros-noetic-uuid ros-noetic-bfl \
  ros-noetic-mbf-costmap-core \
  ros-noetic-gmapping ros-noetic-hector-slam ros-noetic-slam-karto \
  ros-noetic-ar-track-alvar ros-noetic-rtabmap-ros \
  ros-noetic-joy ros-noetic-octomap \
  ros-noetic-teleop-twist-keyboard \
  python3-sklearn libpcap-dev
```

个别带通配符的（教程里 `costmap*`、`hector*` 等）如报"找不到包"，单独按提示名补装即可。

### ✅ 阶段 4 验收
4.1 和 4.2 两条命令都跑完无 `Unable to locate package`、无 error。

---

## 阶段 5：编译

### 5.1 按官方教程顺序：先编雷达 msgs，再全量（教程 4.3①）

```bash
cd ~/wheeltec_robot
# 若雷达是镭神（N10/N10P/M10P），先单独编译 msgs：
catkin_make -DCATKIN_WHITELIST_PACKAGES="lslidar_msgs"
# 再解除白名单，编译其余全部：
catkin_make -DCATKIN_WHITELIST_PACKAGES=
source devel/setup.bash
echo "source ~/wheeltec_robot/devel/setup.bash" >> ~/.bashrc
```

### 5.2 编译报错对照表

| 报错关键字 | 原因 | 处理 |
|---|---|---|
| `xxx_msgs` 找不到 / `Could NOT find xxx` | 缺 ROS 依赖 | `sudo apt install ros-noetic-xxx`（教程 4.2⑤ 原则：带 msgs 的都是 ROS 包） |
| `serialConfig` 缺失 | 缺 serial 包 | `sudo apt install ros-noetic-serial` |
| `OpenCV 4.x+ requires enabled C++11 support`（darknet_ros） | Orin + Noetic 的 cv_bridge 冲突 | 官方教程 4.3⑩ 两种方案（见阶段 7.4），**初期已把该包移出，可先忽略** |
| `SyntaxError: invalid syntax`（python 脚本） | 用了 melodic 版源码，python2 语法 | 见 5.3 批量修复 |
| ` fatal error: xxx.h: No such file` | 缺系统库 | `sudo apt install <报错提示的库名>-dev` |

### 5.3 若误用了 melodic 源码：python2→3 批量修复

```bash
cd ~/wheeltec_robot/src
grep -rl "#!/usr/bin/env python" . | xargs sed -i 's|#!/usr/bin/env python$|#!/usr/bin/env python3|'
```

改完回到工作空间重新 `catkin_make`。仍有个别脚本跑不起来的（用了 `xrange`、`print` 语句等），单独 `2to3 -w 文件名` 修。

### ✅ 阶段 5 验收
`catkin_make` 最后无 error；`ls devel/lib | head` 能看到生成的可执行文件；新终端 `roscd turn_on_wheeltec_robot` 能进入包目录。

---

## 阶段 6：串口设备规则（udev）—— 车能不能被认出来的关键

**原理**（官方教程 2.2）：轮趣通过 CH9102 芯片的 USB 序列号区分设备——STM32 底盘=0002、雷达=0001、语音=0004、惯导=0003。udev 规则把它们映射成**固定设备名**（如 `/dev/wheeltec_controller`），店家代码里写死这些名字。**这套外设此前在 Nano 上工作正常，序列号已经设好，跟着 USB 设备走，换 Orin 不用重设**。

### 6.1 在 Orin 上执行

```bash
cd ~/wheeltec_robot/src/turn_on_wheeltec_robot/scripts
cat wheeltec_udev.sh        # 先看一眼，确认它给哪些序列号建了什么设备名
sudo ./wheeltec_udev.sh
# 按提示重新插拔 STM32、雷达的 USB 线（或直接重启）
ls -l /dev/wheeltec*
```

### 6.2 验证与排错

```bash
ls -l /dev/wheeltec*               # 期望看到 wheeltec_controller（底盘）、wheeltec_lidar（雷达）
dmesg | grep -iE "ch9102|ttyUSB|ttyACM" | tail   # 没有 wheeltec 设备时看这里
```

- 没有 `/dev/wheeltec*` 但有 `/dev/ttyUSB0`：udev 规则没生效 → 检查序列号是否为 0002/0001（Windows 上用店家【CH9102 修改串口号】工具查改，见教程 2.2②）；
- 设备存在但代码打不开（Permission denied）：`sudo chmod 666 /dev/wheeltec_controller`（udev 规则正常的话不需要这步）。

### ✅ 阶段 6 验收
`/dev/wheeltec_controller` 存在，且当前用户可读写。

---

## 阶段 7：第一次让车动（⚠️ 全程架空车轮）

### 7.1 先核对两个"选择文件"（教程 4.4 / 5.1）

```bash
grep -n "car_mode" ~/wheeltec_robot/src/turn_on_wheeltec_robot/launch/turn_on_wheeltec_robot.launch
# car_mode 的 default 值必须与你的车型一致（影响里程计、导航参数）
grep -n "args" ~/wheeltec_robot/src/turn_on_wheeltec_robot/launch/wheeltec_lidar.launch
# 雷达型号选择：看雷达壳体丝印（N10/N10P/M10P/LD14…），把默认值改成你的型号
```

### 7.2 启动底盘

```bash
source ~/wheeltec_robot/devel/setup.bash
roslaunch turn_on_wheeltec_robot turn_on_wheeltec_robot.launch
```

### 7.3 验证数据流（另开一个终端）

```bash
rostopic list                  # 应看到 /odom /imu /cmd_vel 及雷达话题
rostopic hz /odom              # 应有稳定频率（~50Hz 或按厂家设定）
rostopic echo /odom -n 3       # 用手转动车轮，position/velocity 应变化
```

### 7.4 键盘遥控（架空测试）

```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
# 按键给速度，观察：轮子转向与按键方向一致、松键即停
rostopic echo /cmd_vel   # 同时观察指令是否正确下发
```

> 若要用官方教程里的 **darknet_ros** 等深度学习包（阶段 3 移出的），此时再按教程 4.3⑩ 处理：
> ① orin nano 方案：改 `~/wheeltec_robot/devel/share/cv_bridge/cmake/cv_bridgeConfig.cmake` 的 opencv 路径（教程 18 页有逐行改法）；
> ② orin nx 方案：编译 gitee 版 cv_bridge（https://gitee.com/bingobinlw/cv_bridge），并在 darknet_ros 的 CMakeLists.txt 里 `set(cv_bridge_DIR "/home/wheeltec/cv_bridge/build/devel/share/cv_bridge/cmake")`——**这也是推荐用户名叫 wheeltec 的原因**。

### ✅ 阶段 7 验收
键盘指令 → 轮子按预期方向转动；`/odom` 有正确反馈；放地上低速试跑正常、可控、可急停。

---

## 阶段 8：进阶功能（按需选做）

| 功能 | 教程章节 | 要点 |
|---|---|---|
| 2D 建图（gmapping/karto/cartographer） | 教程 4.3② | `roslaunch turn_on_wheeltec_robot mapping.launch`，雷达型号必须先选对 |
| 导航 | 教程 4.4 | `navigation.launch`；`params_costmap_car` 里的车型参数要与 car_mode 一致 |
| rtabmap 3D/视觉建图 | 教程 4.3③ | 拷贝 camera_info 到 `~/.ros/`；主控与 PC 端 rtabmap 版本要一致 |
| 相机（Astra/Realsense） | 教程 4.3⑤⑥ | Astra：装 rgbd-launch/libuvc 系列后 `sudo ./create_udev_rules` 再拔插相机 |
| 网页看图 | 教程 4.3⑦ | `ros-noetic-async-web-server-cpp`（阶段 4 已含） |
| 语音模块 | 教程 4.3⑧ | 没买就保持移出状态 |

---

## 阶段 9：多机通信（PC ↔ 车上 AGX Orin）

**约定：车上 AGX = ROS master**（roscore/底盘节点都在它上面），PC 只跑 rviz 等工具。

### 9.1 两边各写 3 行（写进 ~/.bashrc）

```bash
# ===== 车上 AGX =====
export ROS_MASTER_URI=http://<AGX的IP>:11311
export ROS_HOSTNAME=<AGX的IP>

# ===== PC（Ubuntu/虚拟机）=====
export ROS_MASTER_URI=http://<AGX的IP>:11311
export ROS_HOSTNAME=<PC的IP>
```

> **两边都要设 `ROS_HOSTNAME`/`ROS_IP`**——只设一边的经典症状：`rostopic list` 正常，但 `echo` 没数据。
> Windows 本机没有 ROS：①VMware 里装 Ubuntu 20.04 + Noetic，网卡设**桥接模式**（NAT 收不到组播）；②或 WSL2（需 netsh 端口转发，麻烦）；③或干脆 NoMachine/VNC 远程 AGX 桌面看 rviz。

### 9.2 时间同步（不做必踩 TF 的坑）

```bash
# 两边都装：
sudo apt install -y chrony
sudo timedatectl set-ntp true
timedatectl    # 对比两边时间，差 >1s 就要查 NTP
```

### 9.3 防火墙

```bash
sudo ufw status        # Ubuntu 默认 inactive；若 active：sudo ufw allow 11311/tcp
```

### ✅ 阶段 9 验收
PC 上 `rostopic list` 能看到车上的话题；rviz（Fixed Frame 设为 `odom`）添加 `/scan` 能看到点云、且点云随车移动。

---

## 阶段 10：上车固定与供电（硬件）

1. **供电是硬门槛**：AGX Orin 开发套件为 **19V DC 输入**，满血 MAXN ~60W。车电池（常 12~24V）不能直接接，需 DC-DC 模块（升/降压到 19V，功率 ≥ 90W 留余量）；
2. **功耗档位**：`sudo nvpmodel -q` 查看可选档。上车建议用中档（如 30W/50W）平衡续航与算力；编译/调试时再临时 MAXN；
3. **走线**：STM32 USB、雷达 USB 接 AGX 的 USB-A 口（udev 按序列号匹配，哪个口都行）；相机按类型接；
4. **强烈建议**：整套系统**先在桌面上把阶段 0~9 全部跑通**，再装车固定——装车后排查问题难度翻倍；
5. 拆 Nano 之前：`tar czf ~/nano_backup.tar.gz ~/wheeltec_robot ~/ws ~/.bashrc` 把旧车上的代码先备份出来。

---

## 附 1：故障速查表

| 症状 | 多半是 | 处理 |
|---|---|---|
| `catkin_make` 找不到 `turn_on_wheeltec_robot` 包 | 没 source | `source ~/wheeltec_robot/devel/setup.bash` |
| launch 报 `device or resource busy / Permission denied`（串口） | udev 没生效 | 回阶段 6，查序列号与 /dev/wheeltec* |
| `rostopic list` 有 /cmd_vel 但车不动 | 底盘串口没通 / 方向键没按对（先点 i） | 看 launch 终端有没有 serial 报错；echo /cmd_vel 确认指令 |
| rviz 没有点云 | 雷达型号没选对 / TF 缺 | 阶段 7.1；`rosrun rqt_tf_tree rqt_tf_tree` 看 TF 树 |
| PC 能 list 不能 echo | ROS_HOSTNAME/ROS_IP 没设全 | 阶段 9.1 |
| TF 报 extrapolation / 时间戳错乱 | 两机时间不同步 | 阶段 9.2 |
| 编译时内存耗尽 | 并发太高（Orin 64G 基本不会） | `catkin_make -j2` |
| apt 报 404 / hash sum mismatch | 源不对（用了 x86 源） | 回阶段 1.1，确认是 ubuntu-ports |

## 附 2：最终验收清单

- [ ] `cat /etc/nv_tegra_release` = R35.x，用户 wheeltec
- [ ] `rosversion -d` = noetic，`roscore` 正常
- [ ] `rosdepc` / 依赖全部装齐，`catkin_make` 零 error
- [ ] `/dev/wheeltec_controller`、`/dev/wheeltec_lidar` 存在
- [ ] `rostopic list` 有 /odom /imu /scan；echo /odom 转轮有反馈
- [ ] 架空键盘遥控：方向正确、松键即停
- [ ] 落地低速试跑 + 急停验证
- [ ] PC rviz 显示 /scan 点云（多机通信通）
- [ ] 供电方案确认（19V DC-DC），功耗档位设定
- [ ] Nano 旧工作空间已备份

## 附 3：给 AI 的上下文卡片（求助时把这段连同报错一起发）

```text
【任务】在轮趣 WHEELTEC ROS 小车上，用 Jetson AGX Orin 作为主控完成 ROS1 Noetic 环境搭建与底盘驱动。
【硬件】AGX Orin 64GB 开发套件（JetPack 5.1.5 / L4T R35.x / Ubuntu 20.04.6 / aarch64，CUDA 11.4，TensorRT 8.5）；
底盘为轮趣 STM32 控制板（CH9102 USB 串口，序列号 0002），雷达 <填你的型号，序列号 0001>，相机 <无/型号>。
【软件】ROS1 Noetic（ros-noetic-desktop-full），工作空间 ~/wheeltec_robot（店家 noetic 版源码），
rosdepc 管理依赖，catkin_make 编译，udev 已配置（/dev/wheeltec_controller、/dev/wheeltec_lidar）。
【网络】路由器 192.168.9.x；AGX IP=<填>；PC 为 Windows + MobaXterm（rviz 用 VMware 桥接 Ubuntu 20.04 / NoMachine）。
【约定】
1. 禁止全局 apt upgrade，禁止升级 nvidia-*/l4t-* 包；
2. ROS 命令前 source ~/wheeltec_robot/devel/setup.bash；
3. 底盘测试时车轮必须架空；melodic 包名一律映射为 noetic；python 一律 python3；
4. 官方教程为《ROS 导航机器人搭建教程 V1.0》(2024/07/26)，其第 4 章适用于本场景。
【当前阶段】<填：如"阶段 5 编译，报错如下：…">
```

---

*对应关系备忘：阶段 1↔教程 4.1②；阶段 2↔教程 4.1③④；阶段 4↔教程 4.2③④；阶段 5↔教程 4.2⑤/4.3①；阶段 6↔教程 2.2/4.2②；阶段 7↔教程 4.4/5.1；阶段 8↔教程 4.3；阶段 9↔教程 2.3③多机通信。*

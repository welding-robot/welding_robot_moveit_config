## UR5+realsense D415+torch moveit setup

### 环境配置
1. 系统环境配置
- ubuntu24.04

2. 软件环境配置
- ros2 jazzy
- ros-jazzy-xacro
- ros-jazzy-joint-state-publisher-gui
- ros-jazzy-moveit*


### 编译
1. 下载urdf仓库
```
git clone git@github.com:welding-robot/welding_robot_description.git
```
2. 编译代码
```
cd welding_robot_description
colcon build
source install/setup.bash
```
3. 下载当前仓库代码
```
git clone git@github.com:welding-robot/welding_robot_moveit_config.git
```
4. 编译代码
```
cd welding_robot_moveit_config
colcon build
source install/setup.bash
```

### 可视化
1. 启动rviz(不与isaac sim一起使用)
```
ros2 launch welding_robot_moveit_config demo.launch.py
```
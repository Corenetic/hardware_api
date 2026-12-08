# Monte02 API

[Monte02 CommandLine](https://corenetic.feishu.cn/wiki/AgnbwG4q3inAwdkKxU6cLTVqn6G)

工控机、AGX安装hardware\_api客户端\(支持的操作系统：`ubuntu`，agx\&x86默认已经全局安装对应版本）：

**方式1（推荐）：python、c\+\+**

- 先配置deb仓库【稳定版】：https://deb\.corenetic\.ai/help

- 安装最新正式版本  `apt install corenetic-robot-hardware-api`

- 或者安装指定版本  `apt install corenetic-robot-hardware-api=2.2.6`

> 默认安装目录：`/opt/corenetic/lib`
> 
> - C\+\+开发
> 
>     - so: `export LD_LIBRARY_PATH=/opt/corenetic/lib:${LD_LIBRARY_PATH}`
> 
>     - 头文件：`/opt/corenetic/include/robot_hardware_api/robot_hardware_api.h`
> 
> - Python开发
> 
>     - so: `export PYTHONPATH=/opt/corenetic/lib:${PYTHONPATH}`
> 
> 



**方式2：python**

- 创建python虚拟环境：`python3 -m venv .venv`

- 使用虚拟环境：`source .venv/bin/activate`

```Bash
pip config set global.extra-index-url https://pypi.yuanluo.cloud/simple/
pip config set global.trusted-host pypi.yuanluo.cloud
pip install robot-hardware-api
# 或者一行命令安装
# pip install robot-hardware-api --index-url https://pypi.yuanluo.cloud/simple/ --trusted-host pypi.yuanluo.cloud
pip show robot-hardware-api
```

```Bash
python3 -c "from RobotLib import Robot; robot = Robot('192.168.11.3:50051', 'my_app_name', ''); succ, pose = robot.get_arm_position(1); print(f'成功获取末端位姿：{pose}' if succ else '获取失败')"
```


# 使用环境

使用前提条件：使用API的电脑需要安装grpc插件，安装步骤示例如下：

```Bash
cd /home/corenetic/set_arm_enable
git clone https://github.com/grpc/grpc
cd /home/corenetic/grpc/
git submodule update --init
mkdir -p cmake/build
cd cmake/build
cmake  ../..
make
sudo make install
```

# 使用示例

使用简单流程如下，详细参见例程\(api\_sample\.tar\.gz\)：

实例化robot（robot只能实例化一个）——》使能——》设置模式——》设置状态——》xxx操作

如获取关节角度：

```Python
from RobotLib import Robot
    appName="my_name" #应用程序的名字，请勿重复
    robot = Robot("192.168.11.3:50051", appName, "")
    component_type = 1
    robot.set_arm_enable(component_type, 1)
    robot.set_arm_mode(component_type, 1) 
    robot.set_arm_state(component_type, 0)
    success, angles = robot.get_arm_servo_angle(1)
    print(f"Success: {success}, L get_arm_servo_angle: {angles}")
```

# API详细说明



关节id和名称对应关系

```Plain Text
# 关节id和名称对应关系
腰：  {1, "body_joint_1"},       {2, "body_joint_2"},       {3, "body_joint_3"},   
头部：{4, "head_joint_1"},       {5, "head_joint_2"},   
左臂：{6, "left_arm_joint_1"},   {7, "left_arm_joint_2"},   {8, "left_arm_joint_3"},   {9, "left_arm_joint_4"},   {10, "left_arm_joint_5"},  {11, "left_arm_joint_6"},  {12, "left_arm_joint_7"}, 
右臂：{13, "right_arm_joint_1"}, {14, "right_arm_joint_2"}, {15, "right_arm_joint_3"}, {16, "right_arm_joint_4"}, {17, "right_arm_joint_5"}, {18, "right_arm_joint_6"}, {19, "right_arm_joint_7"};

```


# MAVsim 是什么？

## 一、MAVsim 的定义

### 基本概念

**MAVsim** = **MAV** + **Simulation**

- **MAV** = **Micro Air Vehicle**（微型飞行器）或 **Micro Aerial Vehicle**
- **Simulation** = 仿真

**MAVsim** = **微型飞行器仿真平台**

---

## 二、MAV 的含义

### MAV（Micro Air Vehicle）

**定义**：小型或微型无人机/飞行器

**特点**：
- 尺寸小（通常翼展小于15cm）
- 重量轻
- 用于侦察、监视等任务

**在你的项目中**：
- 虽然你的项目是"固定翼无人机"，但代码框架来自MAVsim
- MAVsim是一个通用的无人机仿真框架，可以用于各种尺寸的无人机
- 你的项目使用的是固定翼无人机的动力学模型

---

## 三、MAVsim 的来源

### 原始项目

**MAVsim** 是由 **Randal Beard** 教授开发的仿真平台

**相关信息**：
- **作者**：Randal Beard（杨百翰大学，Brigham Young University）
- **教材**：《Small Unmanned Aircraft Theory and Practice》
- **GitHub**：https://github.com/byu-magicc/mavsim_public
- **用途**：用于教学和研究的小型无人机仿真平台

### 你的项目与MAVsim的关系

你的项目是基于MAVsim框架扩展的：

1. **基础框架**：使用MAVsim的仿真框架
2. **扩展功能**：在MAVsim基础上添加了多机协同功能
3. **文件命名**：保留了MAVsim的命名习惯

---

## 四、项目中的MAVsim文件

### 主要文件

| 文件名 | 类型 | 作用 |
|--------|------|------|
| `New_mavsim_chap12.slx` | Simulink模型 | 单机仿真模型（第12章版本） |
| `mavsim_show.slx` | Simulink模型 | 多机显示模型 |
| `mavsim_trim.slx` | Simulink模型 | 配平计算模型 |
| `mav_dynamics.m` | MATLAB函数 | 无人机动力学模型 |
| `autopilot.m` | MATLAB函数 | 自动驾驶仪（注释：autopilot for mavsim） |

### 文件命名规律

**`mavsim_xxx.slx`**：
- `mavsim` = 仿真平台名称
- `xxx` = 功能描述
  - `chap12` = 第12章（路径规划章节）
  - `show` = 显示/可视化
  - `trim` = 配平计算

**`New_mavsim_chap12.slx`**：
- `New` = 新版本
- `mavsim` = 仿真平台
- `chap12` = 第12章版本（包含路径规划功能）

---

## 五、MAVsim 的版本演进

### 不同章节版本

MAVsim按照教材章节组织，不同章节对应不同功能：

| 章节 | 功能 | 对应文件 |
|------|------|---------|
| Chapter 5 | 配平计算 | `mavsim_trim.slx` |
| Chapter 7 | 传感器模型 | `sensors.m` |
| Chapter 8 | 状态估计 | `estimate_states.m` |
| Chapter 9 | 制导模型 | `guidance_model1.m` |
| Chapter 10 | 路径跟踪 | `path_follow1.m` |
| Chapter 11 | 路径管理 | `path_manager1.m` |
| Chapter 12 | 路径规划 | `New_mavsim_chap12.slx` |

**你的项目使用**：
- `New_mavsim_chap12.slx` - 这是最完整的版本，包含所有功能

---

## 六、MAVsim 的核心组件

### 1. 动力学模型

**文件**：`mav_dynamics.m`

**作用**：
- 实现固定翼无人机的6自由度动力学方程
- 考虑气动力、重力、推力
- 输出12个状态量（位置、速度、姿态角、角速度）

### 2. 自动驾驶仪

**文件**：`autopilot.m`

**作用**：
- 飞行控制系统
- 将期望指令转换为控制面偏转
- 实现PID控制

### 3. 传感器模型

**文件**：`sensors.m`

**作用**：
- 模拟GPS、IMU、气压计等传感器
- 添加噪声和偏置
- 模拟真实传感器特性

### 4. 状态估计

**文件**：`estimate_states.m`

**作用**：
- 使用卡尔曼滤波融合传感器数据
- 估计真实状态

### 5. 路径规划与管理

**文件**：
- `path_planner1.m` - 路径规划
- `path_manager1.m` - 路径管理
- `path_follow1.m` - 路径跟踪

---

## 七、为什么叫MAVsim？

### 历史原因

1. **教学工具**：
   - 最初为教学开发
   - 用于演示小型无人机的飞行控制

2. **通用框架**：
   - 虽然叫MAVsim，但可以用于各种尺寸的无人机
   - 你的项目是固定翼无人机，也使用这个框架

3. **命名习惯**：
   - 保留了原始命名
   - 便于识别和追溯

---

## 八、在你的项目中的意义

### 1. 基础框架

- ✅ 提供了完整的仿真框架
- ✅ 包含动力学、控制、传感器等模块
- ✅ 可以直接使用或在此基础上扩展

### 2. 代码结构

- ✅ 代码组织清晰
- ✅ 模块化设计
- ✅ 易于理解和修改

### 3. 扩展基础

- ✅ 你的项目在此基础上添加了多机协同功能
- ✅ 保留了MAVsim的核心结构
- ✅ 便于维护和扩展

---

## 九、总结

### 简单回答

**MAVsim** = **微型飞行器仿真平台**

- **MAV** = Micro Air Vehicle（微型飞行器）
- **sim** = Simulation（仿真）
- **MAVsim** = 一个用于小型/微型无人机仿真的MATLAB/Simulink平台

### 在你的项目中

1. **基础**：你的项目基于MAVsim框架
2. **扩展**：在MAVsim基础上添加了多机协同功能
3. **文件**：`New_mavsim_chap12.slx` 是主要的仿真模型
4. **来源**：由Randal Beard教授开发，用于《Small Unmanned Aircraft Theory and Practice》教材

### 重要提示

- ✅ **MAVsim只是一个名称**，不代表只能用于微型无人机
- ✅ 你的项目是**固定翼无人机**，同样可以使用这个框架
- ✅ 框架是通用的，可以用于各种尺寸的无人机仿真

---

## 十、相关资源

### 原始项目

- **GitHub**：https://github.com/byu-magicc/mavsim_public
- **教材**：《Small Unmanned Aircraft Theory and Practice》
- **作者**：Randal Beard

### 学习资源

- 可以查看原始MAVsim项目了解基础结构
- 阅读教材理解理论背景
- 参考原始代码学习实现方法

---

**总结：MAVsim是一个通用的无人机仿真平台名称，你的项目基于这个框架，但扩展了多机协同功能。**


# 📱 Android 蓝牙控制 App —— Cursor 提示词

## 🎯 项目目标
开发一个基于 **蓝牙通信** 的 Android 应用，用于控制嵌入式设备（如机器人/小车）。

应用包含两个核心页面：
1. 控制页面（类似游戏操作）
2. 设置页面（自定义指令）

---

## 🧠 总体设计要求
- 使用 **Kotlin + Android Studio**
- 最低支持 Android 8.0+
- 使用 **Bluetooth Classic（SPP）通信**
- 采用 **MVVM 或简洁架构（不强制复杂）**
- UI 流畅、低延迟
- 支持横屏控制（核心交互页面）

---

## 📡 蓝牙模块要求
实现以下功能：

- 扫描附近蓝牙设备
- 连接指定设备（保存历史设备）
- 建立稳定 Socket 通信
- 提供方法：
  ```kotlin
  fun sendCommand(cmd: String)
  ```
- 自动重连（可选优化）

---

## 🎮 页面1：控制页面（核心）

### 🧭 页面特性
- 强制 **横屏模式**
- UI 模仿「和平精英开车操作」

### 🎯 控制逻辑

#### 左侧区域（方向控制）
- 虚拟摇杆 / 触摸区域
- 控制方向：
  - 上：前进
  - 下：后退
  - 左：左转
  - 右：右转
- 支持组合方向（前+左）

#### 右侧区域（动力控制）
- 按钮或滑动区域
- 控制：
  - 油门（加速）
  - 刹车

---

### ⚙️ 控制触发规则（关键）

每个动作必须支持：

| 动作 | 按下发送 | 松开发送 |
|------|--------|----------|
| 前进 | cmd_forward_press | cmd_forward_release |
| 后退 | ... | ... |
| 左转 | ... | ... |
| 右转 | ... | ... |
| 油门 | ... | ... |

👉 所有指令从「设置页面」读取（动态配置）

---

### 📤 示例发送逻辑
```kotlin
buttonForward.setOnTouchListener { _, event ->
    when(event.action) {
        MotionEvent.ACTION_DOWN -> sendCommand(config.forwardPress)
        MotionEvent.ACTION_UP -> sendCommand(config.forwardRelease)
    }
    true
}
```

---

## ⚙️ 页面2：设置页面

### 🎯 功能目标
允许用户自定义 **每个按键的指令**。

---

### 🧾 配置项示例

每个动作包含：

- 按下发送内容
- 松开发送内容

#### 示例：

| 控制项 | 按下指令 | 松开指令 |
|--------|----------|----------|
| 前进 | "F" | "S" |
| 后退 | "B" | "S" |
| 左转 | "L" | "S" |
| 右转 | "R" | "S" |

---

### 💾 数据存储
使用：
- `SharedPreferences` 或
- `DataStore（推荐）`

示例：
```kotlin
data class ControlConfig(
    val forwardPress: String,
    val forwardRelease: String,
    val backPress: String,
    val backRelease: String,
    val leftPress: String,
    val leftRelease: String,
    val rightPress: String,
    val rightRelease: String
)
```

---

## 🔄 页面交互关系

- 控制页面启动时加载配置
- 设置页面修改后实时生效或返回刷新

---

## 🧩 UI 设计建议

### 控制页面
- 左右分区（50% / 50%）
- 左侧：半透明摇杆
- 右侧：按钮（油门/刹车）
- 风格偏游戏化（深色 + 发光）

### 设置页面
- 表单风格
- 每个控制项一个卡片
- 输入框 + 保存按钮

---

## 🚀 可选扩展（Cursor可自由发挥）

1. 蓝牙连接状态提示（已连接/断开）
2. 震动反馈（按下时）
3. 长按连续发送（可选）
4. 自定义按键布局
5. WebSocket扩展（未来替代蓝牙）

---

## 🧠 给 Cursor 的执行指令

请完成以下内容：

1. 完整 Android 项目结构
2. 蓝牙连接模块（含权限处理）
3. 两个页面的 UI + 逻辑实现
4. 控制事件与蓝牙发送绑定
5. 设置数据持久化
6. 可运行 Demo

---

## ⚠️ 注意事项

- Android 12+ 需要动态蓝牙权限（BLUETOOTH_CONNECT 等）
- 注意线程：蓝牙通信必须在子线程
- 防止 UI 卡顿

---

## ✅ 输出要求

- 提供完整代码
- 每个模块有清晰注释
- 可直接运行

---

🔥 目标效果：
像玩手游一样控制实体设备，低延迟、操作直观、配置灵活。


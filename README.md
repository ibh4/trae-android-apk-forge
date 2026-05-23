# TRAE 安卓造物工坊 / TRAE Android APK Forge

> 零门槛 · 一键生成 APK · 对话做应用  
> No-code friendly · One-click APK generation · Build Android apps by conversation

---

## 中文说明

## 1. 项目简介

**TRAE 安卓造物工坊** 是一个面向普通用户和开发者的 TRAE SOLO Skill。

它帮助用户在对话中完成：

- 安卓开发环境检测
- 安卓开发环境安装与修复
- Android 项目自动创建
- APK 一键构建
- 真机 / 模拟器安装测试

目标是让用户不用先系统学习 Android 开发，也能通过 TRAE 做出一个能运行的小 APK。

一句话：

> **把你的想法变成 Android APK。**

---

## 2. 适合谁用

- 想做自己的小工具 APK，但不熟悉 Android 环境的人
- 想检查本机 Android 开发环境是否可用的人
- 想快速生成拍照、传感器、小游戏、记事本等 APK Demo 的用户
- 想用 TRAE / AI Agent 辅助开发 Android 应用的人
- 想把创意快速做成可安装 APK 的创作者

---

## 3. 核心能力

### 3.1 环境检测

检查本机是否具备 Android 开发能力：

- Android Studio
- JDK / JAVA_HOME
- Android SDK / ANDROID_HOME
- ADB
- Gradle / Gradle Wrapper
- Build Tools
- Platform Tools
- Emulator
- 真机连接状态

输出结果包括：

- ✅ 已安装
- ⚠️ 缺失
- ❌ 配置错误
- 🛠️ 修复建议

---

### 3.2 环境安装

当环境缺失时，Skill 会根据系统类型给出安装路线：

- macOS
- Windows
- Linux

安装内容包括：

- Android Studio
- Android SDK
- JDK
- ADB
- Build Tools
- Emulator
- 环境变量配置

---

### 3.3 一键生成 APK

用户只需要描述想做什么应用，例如：

```text
帮我做一个简单拍照 APK。
```

或：

```text
帮我做一个重力感应平衡球小游戏 APK。
```

Skill 会引导 TRAE 完成：

1. 创建 Android 项目
2. 生成核心代码
3. 配置权限和资源文件
4. 构建 APK
5. 输出 APK 路径
6. 指导安装测试

---

## 4. 两条主线

```text
主线 A：检测环境
识别系统 → 检查 JDK / SDK / ADB / Gradle → 输出检测结果 → 给出修复建议

主线 B：安装环境
判断系统 → 安装 Android Studio / SDK → 配置环境变量 → 验证命令可用
```

后续衔接：

```text
创建项目 → 构建 APK → 安装测试
```

---

## 5. 快速使用 Prompt

### 5.1 检查安卓开发环境

```text
请调用《TRAE 安卓造物工坊》Skill，检查我本机是否具备 Android APK 开发环境。
重点检查 Android Studio、JDK、Android SDK、ADB、Gradle、Build Tools、Emulator 和真机连接状态。
请输出已安装项、缺失项、配置错误项和修复建议。
不要直接创建项目，先只做环境检测。
```

### 5.2 安装或修复环境

```text
请调用《TRAE 安卓造物工坊》Skill，帮我安装或修复 Android 开发环境。
请先判断我的系统类型，再给出 Android Studio、JDK、Android SDK、ADB、Gradle 和环境变量的安装配置步骤。
每一步完成后都要给出验证命令。
```

### 5.3 一键生成 APK

```text
请调用《TRAE 安卓造物工坊》Skill，帮我创建一个 Android APK。
应用需求是：这里填写你的应用想法。
请自动创建项目、生成代码、配置权限、构建 APK，并告诉我 APK 输出路径和安装测试方法。
```

---

## 6. 示例应用

可以用这个 Skill 快速生成：

- 拍照 APK
- 记事本 APK
- 传感器检测 APK
- 重力感应平衡球小游戏
- 今天吃什么转盘 APK
- 本地小工具 APK
- 简单计算器 APK
- 个人效率工具 APK

---

## 7. 推荐展示素材

如果用于社区发帖或比赛展示，建议准备 5 张图：

1. 封面示意图：突出“一键生成 APK、零门槛”
2. Skill 逻辑结构图：展示环境检测 / 环境安装两条主线
3. 安卓环境检测 GIF
4. 生成 APK 文件 GIF
5. APK 测试 GIF

---

## 8. 项目结构建议

```text
trae-android-apk-forge/
├── README.md
├── skill.md
├── config/
│   ├── env_check_rules.yaml
│   └── project_templates.yaml
├── prompts/
│   ├── check_android_env.md
│   ├── install_android_env.md
│   ├── create_apk_project.md
│   ├── build_apk.md
│   └── test_apk.md
├── templates/
│   ├── kotlin_minimal_app/
│   ├── compose_minimal_app/
│   └── sensor_game_app/
├── examples/
│   ├── camera_apk.md
│   ├── balance_ball_game.md
│   └── sensor_checker.md
├── docs/
│   ├── macos_setup.md
│   ├── windows_setup.md
│   ├── android_env_check.md
│   └── apk_build_guide.md
└── assets/
    ├── cover.png
    ├── logic_structure.excalidraw
    └── gifs/
```

---

## 9. 推荐仓库名

推荐使用：

```text
trae-android-apk-forge
```

备选名称：

```text
apk-forge-skill
trae-apk-forge
android-apk-workshop
trae-android-workshop
```

---

## 10. Roadmap

- [ ] 增加 macOS / Windows / Linux 环境检测模板
- [ ] 增加 Gradle 常见报错修复规则
- [ ] 增加 Compose 模板
- [ ] 增加传感器类 APK 模板
- [ ] 增加真机安装测试流程
- [ ] 增加常见 APK Demo 案例

---

## 11. License

MIT License

---

# English

## 1. Overview

**TRAE Android APK Forge** is a TRAE SOLO Skill that helps users create Android APK apps through conversation.

It supports:

- Android development environment check
- Android environment installation and repair
- Android project generation
- One-click APK build
- Device or emulator testing

The goal is simple:

> **Turn your idea into an Android APK.**

---

## 2. Who Is It For?

This Skill is useful for:

- Users who want to build small Android apps without deep Android knowledge
- Developers who want to check their Android setup quickly
- Creators who want to turn ideas into installable APK demos
- TRAE / AI Agent users who want Android app generation workflows
- Beginners who want to create simple APK tools by conversation

---

## 3. Key Features

### 3.1 Environment Check

The Skill checks whether the local machine is ready for Android development:

- Android Studio
- JDK / JAVA_HOME
- Android SDK / ANDROID_HOME
- ADB
- Gradle / Gradle Wrapper
- Build Tools
- Platform Tools
- Emulator
- Connected device status

It reports:

- ✅ Installed
- ⚠️ Missing
- ❌ Misconfigured
- 🛠️ Fix suggestions

---

### 3.2 Environment Installation

If the environment is incomplete, the Skill provides setup guidance for:

- macOS
- Windows
- Linux

It covers:

- Android Studio
- Android SDK
- JDK
- ADB
- Build Tools
- Emulator
- Environment variables

---

### 3.3 One-Click APK Generation

The user can simply describe an app idea:

```text
Help me create a simple camera APK.
```

or:

```text
Help me create a balance ball game controlled by motion sensors.
```

The Skill guides TRAE to:

1. Create an Android project
2. Generate source code
3. Configure permissions and resources
4. Build the APK
5. Locate the APK file
6. Install and test it on device or emulator

---

## 4. Main Workflow

```text
Line A: Environment Check
Detect OS → Check JDK / SDK / ADB / Gradle → Report status → Suggest fixes

Line B: Environment Installation
Detect OS → Install Android Studio / SDK → Configure variables → Verify commands
```

Then continue with:

```text
Create Project → Build APK → Install and Test
```

---

## 5. Quick Prompts

### Check Android Environment

```text
Call the TRAE Android APK Forge Skill to check whether my local machine is ready for Android APK development.
Check Android Studio, JDK, Android SDK, ADB, Gradle, Build Tools, Emulator, and connected devices.
Output installed items, missing items, configuration errors, and fix suggestions.
Do not create a project yet; only perform environment checking.
```

### Install or Repair Environment

```text
Call the TRAE Android APK Forge Skill to install or repair my Android development environment.
Detect my operating system first, then guide me through Android Studio, JDK, Android SDK, ADB, Gradle, and environment variable setup.
Provide verification commands after each step.
```

### Generate an APK

```text
Call the TRAE Android APK Forge Skill to create an Android APK.
App idea: describe your app idea here.
Create the project, generate code, configure permissions, build the APK, and tell me the APK output path and testing method.
```

---

## 6. Example Apps

This Skill can help generate:

- Camera APK
- Notes APK
- Sensor checker APK
- Motion-controlled balance ball game
- Food picker APK
- Local utility APK
- Calculator APK
- Personal productivity APK

---

## 7. Suggested Repository Name

Recommended:

```text
trae-android-apk-forge
```

Alternatives:

```text
apk-forge-skill
trae-apk-forge
android-apk-workshop
trae-android-workshop
```

---

## 8. Roadmap

- [ ] Add macOS / Windows / Linux setup templates
- [ ] Add common Gradle error fix rules
- [ ] Add Jetpack Compose template
- [ ] Add sensor-based APK template
- [ ] Add device installation and testing workflow
- [ ] Add more APK demo examples

---

## 9. License

MIT License

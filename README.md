# NoteApp 口袋笔记

一款基于 Jetpack Compose 开发的轻量级笔记应用，支持分类管理、云端名言灵感、深色模式等丰富功能。

## 📖 项目简介

口袋笔记是一款设计优雅、功能完整的 Android 笔记应用。采用红 + 玫粉主题配色，支持浅色 / 深色模式自适应，帮助用户随时记录灵感、管理知识。

应用包含完整的用户系统（注册 / 登录 / 个人中心）、笔记管理（增删改查 / 置顶 / 分类 / 搜索）以及网络数据（每日名言灵感），适合日常学习、工作、生活中的碎片化记录场景。

## 🎯 主要功能

### 用户系统

- 用户注册与登录（账号密码持久化）

- 个人中心（修改用户名 / 昵称 / 密码）

- 注销账户（自动删除所有笔记数据）

- 退出登录

### 笔记管理

- 创建、编辑、删除笔记

- 笔记置顶 / 取消置顶

- 按标题或内容搜索（防抖优化）

- 笔记列表按置顶状态和更新时间排序

### 分类管理

- 新建自定义分类

- 删除分类（笔记自动迁移至默认分类）

- 按分类筛选笔记列表

### 其他功能

- 每日名言灵感（从 DummyJSON API 获取）

- 深色 / 浅色模式切换（跟随系统或手动设置）

- 用户偏好持久化（主题模式、最近搜索词、自动保存开关）

- 配图链接支持（使用 Coil 加载网络图片）

## 🛠️ 技术栈

|技术|说明|
|---|---|
|语言|Kotlin|
|UI 框架|Jetpack Compose + Material 3|
|架构模式|MVVM + Repository|
|数据库|Room（3 张表：notes /categories/users）|
|网络请求|Retrofit + OkHttp（来源：DummyJSON）|
|状态管理|ViewModel + StateFlow|
|异步处理|Kotlin Coroutines|
|持久化偏好|DataStore（主题 / 搜索词 / 登录状态）|
|图片加载|Coil|
|导航|Navigation Compose|
|最低 SDK|API 24（Android 7.0）|
|目标 SDK|API 34（Android 14）|

## 🚀 运行环境

|项目|要求||
|---|---|---|
|Android Studio|Ladybug|2024.2.1 或更高版本|
|Gradle|8.9（由 wrapper 自动下载）||
|JDK|Java 17||
|Android SDK|API 34||
|最低 Android 版本|Android 7.0（API 24）||
|推荐 Android 版本|Android 14（API 34）||
|设备 / 模拟器|支持 armeabi-v7a /arm64-v8a /x86_64||

### 特殊权限

- `INTERNET`：用于网络请求获取名言

## 📦 运行步骤

1. 克隆仓库

```bash
git clone https://github.com/balaba641/2025003026-NoteApp.git
cd noteapp
```

2. 使用 Android Studio 打开项目

- 选择 `Open an Existing Project`

- 选中项目根目录下的 `build.gradle.kts`

- 等待 Gradle 同步完成

> 首次同步可能需要下载依赖，请确保网络畅通
> 
> 

3. 连接设备或启动模拟器
推荐使用 API 34 的模拟器

4. 运行应用

- 点击工具栏的 Run 按钮（绿色三角形）

- 或使用快捷键 `Shift + F10`

## 📁 项目结构

```Plain Text
app/src/main/java/com/example/noteapp/
├── MainActivity.kt                # 应用入口
├── data/
│   ├── entity/                    # 数据实体
│   │   ├── NoteEntity.kt
│   │   ├── CategoryEntity.kt
│   │   └── UserEntity.kt
│   ├── dao/                       # 数据访问对象
│   │   ├── NoteDao.kt
│   │   ├── CategoryDao.kt
│   │   └── UserDao.kt
│   ├── database/
│   │   └── AppDatabase.kt         # Room 数据库
│   ├── network/                   # 网络层
│   │   ├── ApiService.kt
│   │   ├── RetrofitClient.kt
│   │   └── dto/QuoteDto.kt
│   └── repository/
│       └── NoteRepository.kt      # 数据仓库
├── datastore/
│   └── DataStore.kt               # DataStore 偏好存储
├── viewmodel/                     # ViewModel 和 UiState
│   ├── NoteViewModel.kt
│   └── NoteUiState.kt
├── navigation/
│   └── AppNavigation.kt           # 导航图
└── ui/
    ├── screens/                   # 页面
    │   ├── HomeScreen.kt
    │   ├── EditNoteScreen.kt
    │   ├── NoteDetailScreen.kt
    │   ├── SettingsScreen.kt
    │   ├── ProfileScreen.kt
    │   ├── LoginScreen.kt
    │   └── RegisterScreen.kt
    ├── components/                # 可复用组件
    │   ├── NoteItem.kt
    │   ├── SearchBar.kt
    │   └── LoadingView.kt
    └── theme/                     # 主题样式
        ├── Color.kt
        ├── Theme.kt
        └── Type.kt
```

## 💡 项目亮点

1. 统一的玫红主题：从浅粉到深玫红，深浅色模式下视觉层次鲜明

2. 完整的用户体系：注册 / 登录 / 修改资料 / 注销账户，验证逻辑完整

3. 分类管理：支持新建、删除分类，删除时笔记自动迁移至默认分类

4. 搜索防抖：输入延迟 500ms 后执行查询，减少数据库开销

5. 网络数据融合：随机名言提供灵感，处理加载 / 成功 / 错误状态

6. 良好用户体验：删除笔记 / 分类 / 账户时二次确认，避免误操作
# nyplayer

一个纯 Java 编写的原生 Android 音乐播放器：本地曲库 + 网易云在线搜索，带弹簧滚动歌词、逐字高亮与毛玻璃式播放页。

- 包名：`org.rpawdev.nyplayer`
- 版本：3.2.4（versionCode 59）
- 最低支持：Android 5.0（API 21），targetSdk 34

> 本项目的在线音乐能力基于网易云音乐公开 Web 接口，仅供学习与个人使用，与网易云音乐官方无关。

---

## 功能特性

### 曲库

- 本地音频扫描（MediaStore + 文件系统双通道），按文件夹聚合、逐级浏览
- 支持 mp3 / flac / wav / ogg / m4a / aac / opus / wma / mid / amr 等常见格式
- 可按歌名、歌手、专辑搜索
- 可设为系统「默认音乐应用」，文件管理器点击音频直接打开播放

### 在线（网易云）

- 搜索网易云歌曲，结果分页加载
- 播放地址多源降级：官方接口 → 备用接口 → 外链，每个候选地址先做可用性探测
- 播放地址 8 分钟本地缓存，失败自动重取，带 15 秒看门狗与断网重试
- 首页推荐：流行音乐、术曲精选、Phonk 精选
- 搜索结果自动补全封面与时长

### 歌词

- 解析 LRC / TTML / 网易云 YRC（逐字）三种格式
- 自动读取同名 `.lrc` / `.ttml` 歌词文件
- 网易云原文 + 译文合并显示（按时间戳对齐）
- 弹簧式滚动，当前行缩放弹跳
- 上下第 2 行起景深模糊（BlurMaskFilter）
- 逐字高亮（实验性功能，默认关闭，设置页可开）
- 暂停/播放不会重载歌词，避免高亮闪烁

### 播放器

- 前台播放服务 + MediaSession + 通知栏控制 + 耳机按键
- 圆形封面缓慢旋转，暂停时停在当前角度
- 全屏模糊封面背景 + 呼吸光晕
- 封面页 / 歌词页左右滑动切换
- 自绘进度条，进度平滑追赶而非硬跳
- 播放键半透明亚克力质感，按压有反馈
- 播放模式单按钮四态切换：顺序 / 列表循环 / 单曲循环 / 随机
- 音量面板直接调节系统媒体音量，长按静音
- 状态栏颜色跟随当前专辑封面主色，切歌平滑过渡

### 其它

- 深色 / 浅色主题
- 记住上次播放的歌曲、队列与进度（含在线歌曲）
- 边到边返回手势动画（Android 14+）
- 全局崩溃捕获与独立崩溃展示页

---

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 语言 | Java 17 |
| 构建 | Gradle 8.7 + Android Gradle Plugin 8.6.1 |
| UI | 原生 View / 自定义 View 自绘，无第三方 UI 库 |
| 播放 | `MediaPlayer`（本地文件与网络流共用） |
| 服务 | 前台服务 + 系统 `MediaSession` + `MediaStyle` 通知 |
| 依赖 | **零第三方依赖**（`dependencies {}` 为空） |

---

## 目录结构

```
music-apk/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml          # 权限、Activity、媒体按钮、音频打开 intent-filter
│       ├── java/org/rpawdev/nyplayer/
│       │   ├── MainActivity.java        # 主页：本地曲库 / 网易云推荐与搜索 / 迷你播放器
│       │   ├── PlayerActivity.java      # 播放页：封面、歌词、进度、控制栏、音量面板
│       │   ├── MusicService.java        # 前台播放服务：队列、循环/随机、取址、通知
│       │   ├── MusicRepo.java           # 本地扫描、目录浏览、封面与歌词文件读取
│       │   ├── NetEaseApi.java          # 网易云搜索 / 取址降级 / 歌词 / 推荐
│       │   ├── Lyrics.java              # LRC / TTML / YRC 解析，译文合并，行内进度
│       │   ├── LyricView.java           # 自绘歌词：弹簧滚动、景深模糊、逐字高亮
│       │   ├── NiceSeekBar.java         # 自绘平滑进度条
│       │   ├── BrowseAdapter.java       # 文件夹/歌曲列表适配器
│       │   ├── SongAdapter.java         # 歌曲列表适配器（带过滤）
│       │   ├── Prefs.java               # SharedPreferences 配置与播放记忆
│       │   ├── BlurUtil.java            # 模糊与封面主色提取
│       │   ├── CircleUtil.java          # 圆形封面裁切
│       │   ├── GlowView.java            # 封面呼吸光晕
│       │   ├── Anim.java                # 统一动效（按压、列表瀑布）
│       │   ├── ThemeUtil.java           # 深/浅色主题色板
│       │   ├── SystemBarHelper.java     # 状态栏与导航栏配色
│       │   ├── OptionsDialog.java       # 主题化单选/信息弹窗
│       │   ├── SwitchView.java          # 自绘开关
│       │   ├── CrashHandler.java        # 全局崩溃捕获
│       │   └── ...
│       └── res/
│           ├── layout/                  # activity_main / activity_player / activity_settings ...
│           ├── drawable/                # 图标与背景（全部矢量或 shape）
│           ├── anim/                    # 转场与滑动动画
│           └── values/                  # 主题、字符串
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
└── gradle/wrapper/
```

---

## 构建

### 环境

- JDK 17
- Android SDK Platform 35、Build-Tools 35.x
- Gradle 8.7（仓库自带 wrapper）

### 步骤

```bash
# 1. 配置 SDK 路径（不要提交这个文件）
echo "sdk.dir=/path/to/android-sdk" > local.properties

# 2. 编译 Debug
./gradlew assembleDebug

# 产物：app/build/outputs/apk/debug/app-debug.apk
```

### 签名配置

源码包中已移除签名文件与口令。如需构建已签名的 release 包，在工程根目录新建 `keystore.properties`（已被 `.gitignore` 忽略）：

```properties
storeFile=your-release.jks
storePassword=******
keyAlias=your-alias
keyPassword=******
```

没有该文件时 `assembleRelease` 产出未签名 APK，`assembleDebug` 始终可用。`app/build.gradle` 会自动读取上述配置。

---

## 开源范围建议

### 建议开源

| 内容 | 说明 |
| --- | --- |
| `app/src/main/java/**` | 全部 Java 业务代码 |
| `app/src/main/res/**` | 布局、图标、主题、动画 |
| `AndroidManifest.xml` | 需保留，便于他人构建 |
| `*.gradle` / `gradle/` / `gradlew` | 构建脚本与 wrapper |
| `README.md` / `LICENSE` | 文档与许可证 |

### 不要开源（务必排除）

| 内容 | 原因 |
| --- | --- |
| `nyplayer.jks` | 签名私钥，泄露后他人可签名伪造升级包 |
| `build.gradle` 中的 `storePassword` / `keyPassword` | 明文签名口令 |
| `local.properties` | 本机 SDK 路径等本地环境信息 |
| `app/build/`、`.gradle/`、`.idea/` | 构建产物与 IDE 缓存 |

> 如果已经提交过：仅加 `.gitignore` 不够，需要重写提交历史（`git filter-repo`）并**更换新的签名密钥**。

### 如果你想更保守

也可以只开源「UI 与歌词引擎」这一部分，把在线音乐接口留在私有仓库：

- `LyricView.java`、`Lyrics.java`：弹簧滚动歌词 + 逐字高亮 + 译文合并
- `NiceSeekBar.java`：平滑自绘进度条
- `GlowView.java`、`BlurUtil.java`、`CircleUtil.java`：封面光晕、模糊、圆形裁切
- `Anim.java`、`ThemeUtil.java`、`SystemBarHelper.java`：动效与主题体系

这几个文件不依赖网易云接口，可以直接抽成独立组件库给他人使用。

---

## 免责声明

- 本项目仅用于 Android 开发学习与技术交流，不提供任何音源存储或分发。
- 在线搜索与播放依赖第三方公开接口，接口稳定性与可用性不受本项目控制，会员/无版权歌曲可能无法播放。
- 请勿将本项目用于商业用途；因使用产生的任何版权问题由使用者自行承担。
- 「网易云音乐」为网易公司商标，本项目与其无任何关联。

---

## 许可证

建议采用 [MIT License](https://opensource.org/licenses/MIT)（可自由使用、修改、分发，保留版权声明）。

若你希望禁止商业使用，可改用 `CC BY-NC 4.0` 或自定义许可证，但需注意其与部分开源定义的兼容性。

---

## 联系

- 邮箱：ruansik@163.com
- B 站：<https://space.bilibili.com/1606715615>
- 工作室：<https://524090.xyz>

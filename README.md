# AnTools Harness

AnTools Harness 是一个安卓「工具载体」：本体只提供插件运行环境、权限与外观框架，具体功能由插件（ZIP）提供。包名 `com.antools.harness.liue`，minSdk 24 / target 34。

**从 v1.0demo11fix4 起，本体以 [MIT 许可证](LICENSE)开源**：可以自由使用、修改、再发布，也可以做二次开发。插件是独立作品，版权归各插件作者所有—— MIT 只覆盖本体（宿主、SDK、文档）。

## 文档

| 文档 | 读者 | 说明 |
|---|---|---|
| [应用教程](docs/tutorial.md) | 用插件的人 | 怎么装插件、怎么用、权限怎么管、出问题看哪里 |
| [插件规范 · 真人开发者](docs/spec-human.md) | 写插件的开发者 | 目录结构、basic.txt、权限九类、SDK 全表、整合包、自动化 |
| [插件规范 · AI 开发者](docs/spec-ai.md) | 让 AI 写插件的人 | 同一套技术内容 + 开场提示词、分步流程、自检清单 |

AI 版规范每次开写前会先联网核对最新版：
<https://raw.githubusercontent.com/LiueCreater/AnTools-Harness/main/docs/spec-ai.md>

## 版本与发布

每个版本一个 tag、一个 Release；`versions.tsv` 记录版本清单（tag、APK、源码、交付说明），`versions.json` 记录版本名 → versionCode，供应用内「检查更新」按 code 判新旧。

Release 正文取自当时的交付说明，附件包含该版本的 **APK** 与 **源码 ZIP**。推 tag 由 GitHub Actions 自动建 Release；`bootstrap-trigger` 变化时补建历史版本，都是幂等的。

所有 APK 使用同一签名，可直接覆盖升级；源码 ZIP 内 **不含** keystore。

## 安装

1. 在对应 Release 下载 `AnTools Harness_*.apk`；
2. 允许安装未知来源应用后安装；
3. 首次打开是空主页，从「全部插件 → 安装插件」装本地 ZIP 或 GitHub 插件；
4. 覆盖安装旧版本不需要卸载，插件、排序与设置会保留。

## 仓库结构

```
.
├── README.md
├── LICENSE                         # MIT（本体；插件版权归作者）
├── docs/                           # 教程与两份插件规范
├── versions.tsv                    # 版本发布清单
├── versions.json                   # 版本名 → versionCode（应用内更新检查）
└── .github/
    ├── bootstrap-trigger
    └── workflows/
        ├── release-on-tag.yml
        └── bootstrap-releases.yml
```

仓库不直接存放 APK/源码二进制：`versions.tsv` 记录归档地址，工作流在 runner 下载、`unzip -t` 校验后上传到 Release。

## 插件开发要点

- 插件包是 ZIP：根目录 `basic.txt`（或 `basis.txt`）+ `README.md` + 入口页；
- 支持图标、权限声明、整合包、自动化、分享接收（`accept`）；
- 插件运行在宿主 WebView 内，所有系统能力经宿主桥按 `permissions` 校验；
- 权限分九类，危险权限逐条申请：文件完全访问、相机、**麦克风**、**悬浮窗**、**无障碍**、联网、剪贴板、通知、分享、外部打开、自动化等；
- 完整规则见 `docs/spec-human.md` / `docs/spec-ai.md`。

## 从源码构建

```bash
cd AnToolsHarness
./build.sh v1.0demo11fix4 36
# 产物 build/final.apk
```

依赖 JDK 17、Android SDK platform 34、build-tools 34.0.0（aapt2 / d8 / apksigner / zipalign），不依赖 Gradle。签名需自备 keystore；仓库不提供私钥。

## 安全说明

- 插件与宿主同进程，权限由宿主 API 层拦截，不是操作系统级沙箱；
- 高风险权限会在安装和详情页逐条提示；
- 麦克风、悬浮窗、无障碍三项都需要用户在系统层面另行授权，宿主只能引导，不能代替用户开启；
- 只安装你信任来源的插件。

## 许可

本体代码与文档：MIT，见 [LICENSE](LICENSE)。
第三方插件：版权归各自作者，不适用本仓库的 MIT 许可证。

# AnTools Harness 插件规范 · AI 开发者版 v4.0（对应本体 v1.0demo11fix4）

> 读者：被要求「做一个 AnTools Harness 插件」的 AI。
> 真人开发者请用同目录的《插件规范 · 真人开发者版》，技术内容一致，少了面向 AI 的流程约束。
>
> 本体只提供运行环境（WebView + SDK + 原生能力桥），不内置任何工具；所有功能都由插件提供。
> 本体自 v1.0demo11fix4 起以 MIT 许可证开源，插件版权归插件作者本人，不受本体许可证影响。

---

## 0. 给 AI 的开场提示词（先读这一段，再动手）

**第一步永远是联网核对规范是否为最新版**：尝试访问
`https://raw.githubusercontent.com/LiueCreater/AnTools-Harness/main/docs/spec-ai.md`。
拿到的版本号比本文高，就以线上那份为准；访问失败就继续用本文，并在交付时说明「未能联网核对，依据本地 v4.0」。

核对完规范，按下面的提示词与产出物清单开工——**这些信息必须在写第一行代码前确定，不能边写边改**：

```text
你要为 AnTools Harness 制作一个插件。开始写代码前，先把下面 12 项一次性确定并写进交付说明：

1. 插件名 name（≤40 字，中文，用户看得懂）
2. 简写名 short（≤10 字，主页按钮上显示）
3. 包名 package（反向域名，如 com.yourname.toolname；不能以 com.antools.harness 开头；≤60 字符）
4. 版本 version（从 1.0 起，后续每次改动递增）
5. 作者 author（≤40 字）
6. 一句话简介 brief（≤15 字）
7. 详细介绍 desc（≤600 字，说清能做什么、怎么用、有什么限制）
8. 插件类型 type（tool / automation；不要用已弃用的 appearance）
9. 权限清单 permissions（逐条列出，并写明每条为什么必须；能不要就不要）
10. 入口 entry（默认 ui/index.html）与是否需要设置页 settings（ui/settings.html）
11. README.md 的目录结构（功能、用法、权限说明、已知识制、版本记录）
12. 图标 icon（可选，≤512×512 PNG，放 assets/icon.png）

确定后输出一份「插件设计卡」，等我确认再开始生成文件。
```

确认后按第 0.1 节的流程逐阶段产出；每个阶段结束先自检，再进入下一阶段。

### 0.1 制作流程（按顺序，不要跳步）

| 阶段 | 产出 | 自检点 |
|---|---|---|
| 1 设计卡 | 上表 12 项 + 功能边界 | 包名合规、权限最小化、README 目录齐全 |
| 2 骨架 | `basic.txt`、`README.md`、`ui/index.html`、`ui/app.js`、`ui/style.css` | `basic.txt` 字段齐全；入口路径存在；`antools.js` 不打包 |
| 3 主流程 | 核心功能代码 | 每个 `ant.*` 调用都有 try/catch 与中文报错 |
| 4 权限 | `permissions` 与运行时申请 | 每条权限都有对应功能；未授权路径有提示 |
| 5 设置页 | `ui/settings.html`（可选） | 键名合规、默认值齐全、`ant.ui.back()` 可返回 |
| 6 打包 | `插件名.zip` | 根目录能直接看到 `basic.txt`；无 `antools.js`；无 `__MACOSX` |
| 7 交付 | 安装说明 + 权限说明 + 已知限制 | 用户能照着装、照着用 |

### 0.2 交付前自检清单（逐条打勾）

- [ ] `basic.txt` 六项必填（name / short / package / desc / brief / README）齐全，`permissions` 里没有未定义的权限名
- [ ] 包名唯一、不以 `com.antools.harness` 开头
- [ ] 入口页引用了 `../antools.js`，路径与目录层级一致
- [ ] 没有把 `antools.js` 打进 zip
- [ ] 所有异步调用都 `await` 并 try/catch，错误信息是中文人话
- [ ] 大文件走 `ant.files.size` + `readRange`，没有把整个大文件读进内存
- [ ] 界面使用 `--ant-*` 变量，没有自己铺整页背景、没有硬编码纯黑/纯白
- [ ] 声明了 `mic` 时用 `ant.system.request('mic')` 引导，并处理用户拒绝
- [ ] 声明了 `overlay` 时先查 `ant.system.perms().overlay`，未授权时提示去系统开启
- [ ] 声明了 `accessibility` 时先查 `ant.system.perms().accessibility`，并说明会读屏
- [ ] `README.md` 写清了功能、用法、权限、限制、版本
- [ ] zip 内文件数 ≤400、单文件 ≤30MB、总大小 ≤40MB

### 0.3 常见错误（AI 最容易犯的）

| 错误 | 后果 | 正确做法 |
|---|---|---|
| 把 `antools.js` 打进包 | 安装后 SDK 版本错乱 | 不打包，宿主自动注入 |
| 包名用 `com.antools.harness.xxx` | 安装被拒 | 换自己的域名前缀 |
| 声明了权限但代码没用 | 用户看到多余的危险权限，直接放弃安装 | 删掉不用的 |
| 用 `file.full` 图省事 | 高危提示，用户不敢装 | 先 `file.limited`，确有必要再升 |
| `readBase64` 读 50MB 文件 | 直接失败/OOM | `size` 判断 + `readRange` |
| 自己给页面铺背景 | 壁纸被挡住，与本体风格割裂 | 用 `--ant-surface` |
| 报错抛英文栈 | 用户看不懂 | `catch (e) { ant.toast('...：' + e.message) }` |

---

## 目录（技术部分）

1. 插件是什么
2. 目录结构
3. basic.txt
4. 权限体系
5. 插件页面与样式
6. SDK API
7. 文件、体积与流式读取
8. 安装、更新与导出
9. 整合包
10. 自动化插件
11. 平台能力与已知边界
12. 发布与维护建议

---

## 1. 插件是什么

插件是一个 **ZIP 压缩包**：元信息 + 说明文档 + 网页代码。本体解压到私有目录 `<应用私有目录>/plugins/<包名>/`，用 WebView 打开入口页，插件通过 `ant.*` 调用宿主能力。

- 不编译、不打包 dex、不需要 Android SDK；
- 改一行文本，重装一次插件就生效；
- 插件运行在本体进程的 WebView 里，权限由本体的 API 层拦截，不是操作系统级隔离。

## 2. 目录结构

```
my-plugin.zip
├── basic.txt            # 必填，元信息（UTF-8 纯文本）
├── README.md            # 必填，插件详情页展示，本体负责渲染
├── ui/
│   ├── index.html       # 入口界面（entry 默认指向这里）
│   ├── app.js
│   ├── style.css
│   └── settings.html    # 可选：插件自己的设置页
└── assets/              # 图片等素材，README 可相对路径引用
```

- ZIP 可以整体套一个顶层文件夹（GitHub 仓库 zip 自带 `repo-main/` 前缀），本体能自动识别；
- 安装时本体自动写入 `antools.js`，**不要自己打包它**；
- 入口必须是包内 `.html`，默认 `ui/index.html`。

## 3. basic.txt

一行一个字段，`键: 值`（半角/全角冒号都行），`#` 开头是注释。

| 字段 | 必填 | 说明 | 限制 |
|---|---|---|---|
| `name` | 是 | 插件名，可以重复 | ≤ 40 字 |
| `short` | 是 | 主页按钮上的简写名 | ≤ 10 字 |
| `package` | 是 | 唯一包名 | 形如 `com.demo.toolbox`，≤ 60 字符，不能以 `com.antools.harness` 开头 |
| `desc` | 是 | 详细介绍 | ≤ 600 字 |
| `brief` | 是 | 一句话简介 | ≤ 15 字 |
| `version` | 否 | 版本号，默认 `1.0` | 建议 `1.0` / `1.2.3` |
| `author` | 否 | 作者 | ≤ 40 字 |
| `entry` | 否 | 入口页 | 包内 `.html` |
| `settings` | 否 | 设置页；声明后出现「插件设置」入口 | 包内 `.html` |
| `type` | 否 | `tool` / `automation` / `appearance`（已弃用）/ `bundle` | 自动化插件写 `automation` 并声明 `automation` 权限 |
| `icon` | 否 | 图标，包内 PNG 相对路径 | ≤ 512×512，≤ 2MB |
| `accept` | 否 | 可接收的分享类型，逗号分隔 | MIME 或扩展名 |
| `minApi` | 否 | 最低 SDK 版本，默认 24 | 数字 |
| `permissions` | 否 | 权限声明，逗号分隔 | 只能写第 4 节里的项 |

示例：

```
name: 图片压缩
short: 图片压缩
package: com.antools.imgzip
version: 1.1
author: 你
entry: ui/index.html
desc: 批量把相片压到指定尺寸，支持 JPEG / PNG / WebP 三种输出。
brief: 一键压小照片
permissions: file.limited, ui.toast
```

同名包（同 `package`）安装时由用户选择「同包更新 / 异包重装 / 保留原包」。

## 4. 权限体系

能力默认全关。安装时按 `permissions` 逐项确认，**没勾的调用直接报错**，不会静默降级。

### 4.1 总览

先分「宿主端内 / 宿主端外」，再按作用面分类。插件只申请自己真正要用的条目，不是整类打包。

```
宿主端外（越过宿主边界）
 A 外部活动      net[域名] · share · ui.openExternal · launch.app
 B 物理传感器    camera · mic
 C 文件读写范围  file.limited · file.full
 D 读取状态      clipboard.read · sysinfo · device.info
 E 展示状态      notification · clipboard.write · ui.toast
 F 后台活动      automation · overlay · accessibility

宿主端内（不越过宿主边界）
 G 读写缓存      cache
 H 开放接口      hub
 I 拉起其他插件  launch.plugin
```

三条贯穿全局的规则：

1. **危险能力逐条申请**：相机、麦克风各自一条；后台的自动化、悬浮窗、无障碍也是各自一条。
2. **解码能力 = 文件可达性**：没有“读视频”权限。文件在沙箱里就能解，在共享存储里要 `file.full`。
3. **宿主完整性永不开放**：插件不能装卸插件、不能改宿主设置、不能清别的插件的缓存——不是靠权限拦，是根本没有这些接口。

### 4.2 A 外部活动

| 权限 | 作用 | API | 风险 |
|---|---|---|---|
| `net[域名]` | 只能请求声明过的域名，逗号分隔，支持 `*.example.com` | `ant.http` | ⚠ 数据能发到这些域名 |
| `share` | 拉起系统分享面板 | `ant.share.text` / `ant.share.file` | ⚠ 文件/文字会交给任意应用 |
| `ui.openExternal` | 用浏览器或别的应用打开内容 | `ant.open.url` / `ant.open.file` / `ant.intent.start` | ⚠ 能跳到外部应用 |
| `launch.app` | 把别的应用调到前台 | `ant.launch.app` | ⚠ 可能在你没操作时切走界面 |

- `net` 必须写域名，裸 `net` 无效；只允许 https。
- `ui.openExternal` 的 Intent 只放行 `VIEW`（http/https/content）、`SEND`、`IMAGE_CAPTURE`。

### 4.3 B 物理传感器

| 权限 | 作用 | API | 状态 |
|---|---|---|---|
| `camera` | 调起相机拍照，照片写回沙箱 `captures/` | `ant.intent.start` + `IMAGE_CAPTURE` | 已开放，⚠ 危险 |
| `mic` | 录麦克风声音 | 页面内 `navigator.mediaDevices.getUserMedia({audio:true})` / `MediaRecorder`；授权入口 `ant.system.request('mic')` | 已开放，⚠ 危险 |
| `location` | 定位 | — | 未开放 |
| `motion` | 加速度、陀螺仪、指南针 | — | 未开放 |

**mic 的完整流程**（本版新增）：

```js
// 1) 先看系统层面有没有给宿主录音权限
const st = await ant.system.perms();     // {mic, overlay, accessibility}
if (!st.mic) await ant.system.request('mic');   // 弹系统录音授权

// 2) 再走浏览器标准录音接口，宿主会在 WebView 层再校验一次 mic 声明
const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
const rec = new MediaRecorder(stream);
```

- 没有声明 `mic` 时，WebView 的音频请求会被宿主直接拒绝；
- 声明了但系统权限没给，宿主会先弹系统授权，拒绝后请求失败；
- 录音数据留在插件自己的页面里，宿主不录音、不落盘、不转发。

### 4.4 C 文件读写范围

| 层 | 权限 | 拿到什么 | 风险 |
|---|---|---|---|
| 受限 | `file.limited` | 系统选择器选中或分享进来的文件；改动只在沙箱内做；结果导出到 `AnTools/<包名>/` | 不标危险 |
| 完全 | `file.full` | 受限层全部 + 按路径直接读写共享存储（主卷、SD/U 盘、SAF 授权目录） | ⚠ 危险 |

- `file.full` 隐含 `file.limited`，声明一项即可。
- 完全访问只有 `file.full` 一条路，没有后门。
- **非必要不申请 `file.full`**：批量处理推荐先拷进沙箱改、改完再导出。
- 旧写法 `file.read` / `sandbox.write` / `file.export` / `files.all` 仍能装，但只按受限层放行；新插件直接写 `file.limited` / `file.full`。

### 4.5 D 读取状态

| 权限 | 作用 | API | 风险 |
|---|---|---|---|
| `clipboard.read` | 读剪贴板文本 | `ant.clipboard.read` | ⚠ 可能读到密码、验证码 |
| `sysinfo` | 时间、电量、网络、运行时长 | `ant.system.info` | 只读，不标危险 |
| `device.info` | 机型、系统、ABI、屏幕、存储 | `ant.device.info` | ⚠ 设备指纹 |

`sysinfo` 与 `device.info` 是两条独立权限：前者是“现在几点、还有没有电”，后者是“你用什么机器”。

### 4.6 E 展示状态

| 权限 | 作用 | API | 风险 |
|---|---|---|---|
| `notification` | 以本体名义发系统通知 | `ant.notify.send` / `cancel` | ⚠ 通知来源看起来是本体 |
| `clipboard.write` | 写剪贴板 | `ant.clipboard.write` | ⚠ 能改写你复制的内容 |
| `ui.toast` | 界面轻提示 | `ant.toast` | 不标危险 |

### 4.7 F 后台活动

| 权限 | 作用 | API | 风险 |
|---|---|---|---|
| `automation` | 注册由宿主闹钟调度的后台任务 | `ant.automation.*` | ⚠ 能在你没打开插件时运行 |
| `overlay` | 申请「显示在其他应用上层」，并挂一个悬浮球入口 | `ant.system.request('overlay')`、`ant.overlay.show(label)` / `hide()` | ⚠ 能浮在别的应用上面 |
| `accessibility` | 申请无障碍服务，读屏文字、按文字/坐标点击、模拟返回 | `ant.system.request('accessibility')`、`ant.a11y.texts/click/tap/back` | ⚠ 等于把操作权交给插件 |

**overlay**：宿主只代画一个 **52dp 的圆点**（点击回到本插件、长按移除、可拖动），不代插件渲染任意界面；插件要做浮窗内容，请在自己页面里做。用户没开系统权限时 `show()` 直接报错，先 `request('overlay')` 引导。

**accessibility**：宿主内置一个极简无障碍服务（`AnTools Harness 无障碍服务`），只做四件事——读当前窗口文字、按文字点可点节点、按屏幕坐标点一下、模拟返回。不监听、不记录、不上传。用户必须在系统「无障碍」里手动启用，插件用 `ant.system.perms().accessibility` 判断。

```js
if (!(await ant.system.perms()).accessibility) {
  await ant.system.request('accessibility');   // 跳系统无障碍设置，返回 false 时提示用户手动开启
  return;
}
const texts = await ant.a11y.texts();          // ['设置', 'WLAN', ...]
await ant.a11y.click('WLAN');
await ant.a11y.back();
```

边界：这两个接口只做“申请 + 最小原语”，不提供静默安装、不改别的应用数据、不绕过系统确认。

### 4.8 G / H / I 宿主端内

| 权限 | 类 | 作用 | API |
|---|---|---|---|
| `cache` | 读写缓存 | 独立缓存目录，每插件 35MB，用户可清 | `ant.cache.*` |
| `hub` | 开放接口 | 把数据/文件公开给别的插件，也能读别人的 | `ant.hub.*` |
| `launch.plugin` | 拉起其他插件 | 打开插件页、列出已装插件 | `ant.launch.plugin` / `ant.launch.plugins` |

- `launch.plugin`（内）与 `launch.app`（外）必须分开声明。
- `ant.plugins.open()` 已取消，插件间只能用 `ant.launch.plugin()`。
- `hub` 标危险：数据一旦发布，别的插件能读，宿主不校验内容。

### 4.9 写法与校验

```
permissions: file.limited, net[api.example.com,*.cdn.example.com], clipboard.write
```

- 权限名大小写不敏感，入库/展示/运行时统一用规范名。
- 宿主把 token 展开成能力名：`file.limited` → `file.read` + `sandbox.write` + `file.export`；`file.full` 再加 `files.all`。
- 未授权调用抛「缺少权限 xxx」，其他功能不受影响。

### 4.10 风险提醒清单

安装确认页与插件详情页会把这些单独列出并附人话解释：

`file.full`、`camera`、`mic`、`overlay`、`accessibility`、`net`、`clipboard.read`、`clipboard.write`、`notification`、`share`、`ui.openExternal`、`automation`、`hub`、`launch.app`、`device.info`。

不在此列的（`file.limited`、`ui.toast`、`sysinfo`、`cache`、`launch.plugin`）仍逐项确认，只是不单独弹风险卡。

### 4.11 已撤销的权限

| 旧权限 | 现状 | 改成什么 |
|---|---|---|
| `video.read` | 已撤销，声明会安装失败 | 删掉；公共路径视频用 `file.full` |
| `launch` | 已撤销 | 插件用 `launch.plugin`，应用用 `launch.app` |
| `ant.plugins.open()` | 接口取消 | `ant.launch.plugin()` + `launch.plugin` |

## 5. 插件页面与样式

入口页由本体用 `file://` 加载，运行在独立 WebView 里：

- 必须引 SDK：`<script src="../antools.js"></script>`（入口在 `ui/` 下用 `../`，在根目录用 `./`）；
- 只能加载包内本地资源，外部链接会被拦截；联网用 `ant.http`；
- 页面背景由宿主控制，插件不要铺底色、不要加整页遮罩。

最小示例：

```html
<!doctype html>
<html><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<script src="../antools.js"></script>
</head><body>
<button id="pick">选一张图并压缩</button>
<div id="out"></div>
<script>
document.getElementById('pick').onclick = async function () {
  try {
    var f = await ant.files.pick('image/*');
    var r = await ant.image.compress(f.uri, { maxSide: 1080, quality: 80, format: 'jpeg' });
    document.getElementById('out').textContent =
      '输出：' + r.name + '，' + Math.round(r.size / 1024) + ' KB，' + r.width + '×' + r.height;
  } catch (e) {
    ant.toast(e.message);
  }
};
</script>
</body></html>
```

### 5.1 插件设置页

- `basic.txt` 写 `settings: ui/settings.html`，插件页「⋯」和详情页出现「插件设置」；
- 设置落在沙箱 `settings.json`，通过 `ant.settings.*` 读写；
- 键名只允许 `A-Za-z0-9_.-`，整份上限 16KB；
- 设置页里用 `ant.ui.back()` 返回主界面。

```js
await ant.settings.set('compressSubdir', 'compress');
var all = await ant.settings.all();
await ant.settings.clear();
```

### 5.2 跟随本体样式

宿主把主题注入为 CSS 变量：

| 变量 | 含义 |
|---|---|
| `--ant-bg` / `--ant-surface` / `--ant-surface-solid` | 页面背景（有壁纸时透明）/ 卡片 / 对话框 |
| `--ant-text` / `--ant-sub` / `--ant-faint` | 主 / 次 / 弱文字 |
| `--ant-line` | 分隔线与描边 |
| `--ant-accent` / `--ant-accent-2` / `--ant-accent-3` / `--ant-on-accent` | 主色 / 辅色 / 强调色 / 主色上的文字 |
| `--ant-radius` / `--ant-radius-mode` | 圆角（px）/ `round` 或 `continuous` |
| `--ant-font` | 固定 `sans-serif` |
| `--ant-glass` / `--ant-surface-style` | 是否半透明 / `solid` 或 `translucent` |
| `--ant-dark` | `1` 或 `0` |
| `--ant-wallpaper-alpha` | 壁纸透明度 0–100 |

用法：`background: var(--ant-surface); color: var(--ant-text); border-radius: var(--ant-radius);`

颜色一定合法：不透明 `#RRGGBB`，半透明 `rgba(r,g,b,a)`；不要假设 8 位十六进制。

**主题跟随**：不要自己做深浅色开关。用 `ant.theme()` 取当前值，监听 `ant.onThemeChange(fn)` 或 `antthemechange` 事件。深色下不要用纯黑/纯白，用灰阶。

**壁纸**：插件不要铺整页背景、不要加底部固定遮罩；需要面板时用 `--ant-surface`。

### 5.3 外观设置（宿主端）

背景图、框样式、圆角、主题色全部在「设置 → 外观设置」，草稿模式，点保存才生效。旧 `type: appearance` 插件从 v1.0demo7 起已弃用：能装能开，但不再改变宿主外观。

## 6. SDK API（ant.sdk = 9）

所有异步方法返回 Promise，失败 reject，`e.message` 是给用户看的中文原因。

### 基础

| 方法 | 说明 |
|---|---|
| `ant.info()` | 同步返回 `{pkg, name, version, type, entry, bundle, settings, sandbox, exportDir, cssVars, surfaceStyle, radiusStyle, hasWallpaper, wallpaperTransparency, surfaceAlpha, appearanceSupported:false, appearanceDeprecated:true, granted, dark, api}` |
| `ant.theme()` | `'dark'` / `'light'` |
| `ant.onThemeChange(fn)` | 主题变化回调，返回取消函数 |
| `ant.log(msg)` | 写本体日志（自检页可导出） |
| `ant.toast(msg)` | 轻提示，需 `ui.toast` |

### 文件

| 方法 | 说明 |
|---|---|
| `ant.files.pick(mime, {multiple, source})` | 选文件；`source:'apps'` 走第三方文件管理器，默认系统文档选择器。需 `file.read` |
| `ant.files.pickMany(mime, {source})` | 等价多选 |
| `ant.files.list(dir)` | 列沙箱目录 `[{name, dir, size, path}]` |
| `ant.files.read(path)` / `write(path, data)` | 读写沙箱文本，上限 8MB（UTF-8 字节） |
| `ant.files.remove(path)` | 删沙箱文件/目录，需 `sandbox.write` |
| `ant.files.save(path, name, mime, {subdir})` | 导出到 `AnTools/<包名>/<subdir>/`，需 `file.export` |
| `ant.files.importFile(uri, dest)` | 把选择器给的文件复制进沙箱，需 `file.read` + `sandbox.write` |
| `ant.files.readBase64(pathOrUri)` | 二进制读成 base64，硬顶 32MB 且不超过内存上限 |
| `ant.files.size(pathOrUri)` | `{size}` |
| `ant.files.readRange(pathOrUri, offset, length)` | `{base64, size, total, offset, eof, seekable}`，默认 4MB/块 |
| `ant.files.writeBase64(path, base64, {append})` | 写二进制，单次 ≤8MB，`append` 续写 |

`path` 是沙箱相对路径；绝对路径必须落在本插件沙箱内。

### 图片

`ant.image.info(uri)`、`ant.image.compress(uri, {maxSide, quality, format, out})`、`ant.image.convert(uri, {format, quality, maxSide, out})`，返回 `{path, abs, name, size, width, height, format}`。需 `file.read`，写沙箱需 `sandbox.write`。

### 网络

`ant.http(url, {method, headers, body, timeout})` 及 `.request/.get/.post` → `{status, body, contentType}`；响应上限 2MB；需 `net[域名]`，只允许 https。

### 设备与系统

| 方法 | 说明 |
|---|---|
| `ant.device.info()` | 设备指纹，需 `device.info` |
| `ant.system.info()` | 时间/电量/网络/屏幕快照，需 `sysinfo` |
| `ant.system.perms()` | `{mic, overlay, accessibility}` 当前系统授权状态，**无需权限** |
| `ant.system.request('mic'\|'overlay'\|'accessibility')` | 发起系统授权，需对应插件权限 |

### 悬浮球 / 无障碍

| 方法 | 说明 |
|---|---|
| `ant.overlay.show(label)` | 挂一个悬浮圆点（点击回本插件、长按移除、可拖），需 `overlay` 且系统已授权 |
| `ant.overlay.hide()` | 移除本插件的悬浮球 |
| `ant.a11y.texts()` | 当前窗口可见文字数组（去重、≤300 条），需 `accessibility` |
| `ant.a11y.click(text)` | 找到文字包含该串的可点节点并点击 |
| `ant.a11y.tap(x, y)` | 按屏幕坐标点击 |
| `ant.a11y.back()` | 模拟返回键 |

### 文件增强 / 共享存储

| 方法 | 说明 |
|---|---|
| `ant.fs.stat/mkdir/rename/copy` | 沙箱内文件操作 |
| `ant.fs.public.list/stat/exists/mkdir/copy/move/volumes` | 共享存储，需 `file.full` |
| `ant.fs.public.pickTree()` | SAF 目录授权 |
| `ant.fs.tree.*` | SAF 树内读写，`pick` 返回 `{uri, name, perm, writable, hint}`，写前先 `canWrite` |

### ZIP / 摘要

- `ant.zip.list/create/extract`（解压防护 zip slip，累计受导入上限约束）；
- `ant.crypto.digest/hmac/random`（md5/sha1/sha256/sha512）。

### 通知 / 分享 / 外部打开 / 剪贴板

`ant.notify.send/cancel`、`ant.share.text/file`、`ant.open.url/file`、`ant.intent.start`（VIEW / SEND / IMAGE_CAPTURE 三类）、`ant.clipboard.read/write`。

### 界面 / 设置

`ant.ui.back()`；`ant.settings.get/set/all/clear`。

### 分享收件箱

插件声明 `accept` 且已授权 `sandbox.write` 时，可从别的应用分享文件进来：`ant.inbox.list()` / `clear()`。入口 URL 带 `?share=1`。

### 互通接口（`hub`）

JSON 通道（单值 32KB / 整插件 64KB）：`publish / list / get / remove`；
文件通道（单文件与单插件总量受导入上限约束）：`putFile / listFiles / getFile(pkg, key, {to}) / removeFile / used`。推荐 `getFile` 带 `to`，走流式复制不进 JS 内存。

### 缓存（`cache`）

目录 `plugin_data/<包名>/cache/`，每插件 35MB：`dir / put / get / remove / list / size / clear`。

### 拉起

`ant.launch.plugins()`、`ant.launch.plugin(pkgOrKey)`、`ant.launch.app(pkg, data?, type?)`。

### 视频（只读）

`ant.video.capabilities()`、`ant.video.info(path)`、`ant.video.thumbnail(path, {at, width, out, format, quality})`；转码/动图/裁剪未实现（`E_VIDEO_NOT_READY`）。

### 外观（已弃用）

`ant.appearance.get/apply/reset` 均返回 `{deprecated:true, ...}`；`ant.style.apply/vars` 仍可用。

## 7. 文件、体积与流式读取

两个上限性质完全不同，别混用：

| 上限 | 默认 | 范围 | 管什么 |
|---|---|---|---|
| 文件导入上限 | 32MB | 1–512MB | importFile、分享收件箱、fs.copy、zip 解压/打包累计 |
| 单次读入内存上限 | 8MB | 1–32MB | readBase64、tree.readBase64、分块大小 |

另有 **32MB 直读硬顶**：`readBase64` 无论怎么调都不超过 32MB。

```js
var info = await ant.files.size(path);
var offset = 0, chunk;
do {
  chunk = await ant.files.readRange(path, offset, 4 * 1024 * 1024);
  var bytes = atob(chunk.base64);   // 处理完就丢，不要攒成大字符串
  offset += chunk.size;
} while (!chunk.eof);
```

- `readRange` 返回 `seekable:false` 表示 `content://` 源不支持随机定位，先 `importFile` 进沙箱再流式；
- 文本读写上限 8MB（UTF-8 字节）；
- 64MB 文件走 `readBase64` 峰值 300–500MB，宿主会在可用内存不足 6 倍时直接拒绝。

## 8. 安装、更新与导出

来源：本地 ZIP（可多选）、GitHub 仓库、GitHub Release 附件、任意 `.zip` 直链。

包名冲突三选一：同包更新（保数据）/ 异包重装（清数据）/ 保留原包。

校验规则：包 ≤40MB、文件数 ≤400、单文件 ≤30MB、路径不含 `..`、`basic.txt` 齐全合法、`README.md` 存在、`entry` 存在、包名不冲突。

导出：全部插件页「⋯ → 导出插件」，可导出为独立插件包或整合为一个整合包，落在 `AnTools/Tools/`，导出的 zip 不含注入的 `antools.js`。

## 9. 整合包（`type: bundle`）

```
某整合包.zip
├── basis.txt        # type: bundle
├── README.md
├── 插件1.zip
├── 插件2.zip
├── ui/              # 可选：整合包主页 / settings.html
└── assets/          # 只能放 png
```

- 根目录只允许 `basis.txt`（或 `basic.txt`）、`README.md`、若干 `.zip`、`ui/`、`assets/`；
- 包内插件标识为 `<整合包包名>/<插件包名>`，沙箱 `plugin_data/<整合包包名>/<插件包名>/`；
- 整合包可以有自己的主页（`ui/index.html`）与设置页（`ui/settings.html`），权限按 `basis.txt` 单独算；
- 同名整合包支持「更新整合包」：只换本体文件，不动子插件目录；设置、排序、启用状态、安装时间全部继承；新版删掉的子插件连设置一起清掉；
- 卸载整合包会连带包内插件与数据。

## 10. 自动化插件

`type: automation` + `permissions: automation`。

```js
ant.automation.onJob(async function (job) {
  for (var i = 0; i < (job.files || []).length; i++) {
    await ant.fs.public.move(job.files[i], job.trigger.dest, tree);
  }
  return { ok: true, moved: job.files.length, failed: 0, errors: [] };
});

await ant.automation.register({
  id: 'folderwatch', name: '文件夹搬运',
  trigger: { type: 'file', path: '/storage/emulated/0/Download/in',
             dest: '/storage/emulated/0/AnTools/out', extensions: 'jpg,png',
             intervalMinutes: 5, recursive: false }
});
```

| 触发器 | 字段 | 说明 |
|---|---|---|
| `interval` | `everyMinutes` | 每 N 分钟（1–1440） |
| `daily` | `hour`、`minute` | 每天固定时间 |
| `file` | `path`、`extensions`、`intervalMinutes`、`recursive`、`dest?` | 有匹配文件才启动，`files` 传给 `onJob` |
| `boot` | 无 | 开机或覆盖升级后一次 |

返回值优先读 `ok`，其次 `failed`；失败写 `lastError` 并在自动化中心标红。

执行限制：前台服务 `dataSync`、单次 90 秒、无界面 WebView、不保留页面状态（配置放 `ant.settings`）；`/Android/data` 受系统限制拿不到。

## 11. 平台能力与已知边界

| 能力 | 最低版本 |
|---|---|
| JPEG / PNG 编解码 | 全部（minSdk 24） |
| WebP 有损编码 | 24 |
| HEIF 解码 | 28 |
| AVIF 解码 | 31 |
| 直接写 `/storage/emulated/0/AnTools/` | 24–28 |
| 导出需 SAF 授权目录 | 29+ |

- 插件崩溃只影响当前页面，本体不受影响；
- 长边超过 4096px 会等比缩小（防 OOM）；
- 插件不能装卸插件、改宿主设置、清别人的缓存；
- MIT 开源只覆盖本体，插件版权归作者。

## 12. 发布与维护建议

1. 每次发布改 `version`，并在 README 里写清变更；
2. 权限只增不减地要，用户会记住你多要了什么；
3. 大文件先 `ant.files.size` 再决定直读还是分块；
4. 报错信息写人话，用户看不懂的报错等于没有报错；
5. 屏幕适配用 CSS 变量与 `--ant-radius`，不要硬编码字号与颜色。

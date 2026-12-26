# THE BACKROOMS: NO-CLIP

《THE BACKROOMS: NO-CLIP》—— 后室（Backrooms）题材的单文件网页生存恐怖游戏。
纯程序化贴图与 Canvas 光线投射渲染，无外部资源、无联网依赖；关卡设定考据自 Backrooms Wiki（backrooms-wiki.wikidot.com）。

- **在线玩 / 唯一官方发布地址**：<https://backrooms.541887.xyz>
- 网页版直接开玩；另有 **Android APK** 与 **Windows 单文件 EXE**（下载地址在主站内）
- 作者：一只GLM（抖音号 OrangePoweredGLM）

## 仓库结构

| 路径 | 说明 |
|---|---|
| `game/index.html` | 构建产物：单文件游戏主体（约 890 KB，两千余关） |
| `game/ext/` | 源码模块（`js/` 存档、关卡、渲染、音频、交互、实体；`css/`、`html/`），由构建脚本注入 `game/index.html` |
| `game/dy/` | 抖音互动空间版专用的合规模块 |
| `tools/build.mjs` | 把 `game/ext/` 注入 `game/index.html`（幂等，可反复构建） |
| `tools/synchk.mjs` | 三段 `<script>` 语法检查（`node tools/synchk.mjs game/index.html`） |
| `tools/check_maze.mjs` | 关卡一致性检查（生成器引用 / 贴图键 / 编号唯一性） |
| `tools/probe/probe.mjs` | **真实浏览器实测探针**：puppeteer-core 驱动本机 Edge，逐关进图普查、景区 / 火墙 / 指向标 / 贴图键审计、公告面板；`--assert` 做门禁 |
| `win_launcher/` | Windows 单文件 EXE 启动器（C 源码 + 资源内嵌，MSVC 构建） |
| `apk/` | Android 壳（WebView + 热点联机中继，Kotlin / Gradle） |
| `win/` | 早期 bat 启动方式（仍可用） |

## 构建

```sh
# 1) 修改 game/ext/ 源码后重新注入主 html 并检查语法
node tools/build.mjs
node tools/synchk.mjs game/index.html

# 2) 真实浏览器实测（桌面 / 手机屏幕规格）
cd tools/probe && npm install && cd ../..
node tools/probe/probe.mjs --levels 0,7,!,10,211 --scenery --arrow-shot --arrows --tex-audit --assert
```

### Windows 单文件 EXE

`node win_launcher/build.mjs`（需要 MSVC Build Tools 与 Windows SDK；产物输出到 `deploy/`）。
EXE 内嵌游戏本体与图标，双击后释放到 `%LOCALAPPDATA%\THE_BACKROOMS_NOCLIP\` 并用系统自带 Edge / Chrome 以 `--app` 开独立窗口，不捆绑浏览器内核。冒烟：`win_launcher/smoke.ps1`。

### Android APK

把 `game/index.html` 复制到 `apk/app/src/main/assets/backrooms/index.html` 后：

```sh
gradle -p apk assembleRelease
```

本仓库**不含签名密钥**：构建前请自备 keystore，放到 `apk/app/backrooms.keystore`，并通过环境变量
`BACKROOMS_STORE_PASSWORD` / `BACKROOMS_KEY_PASSWORD` 提供口令。

## 发布

唯一的游戏发布地址是 Cloudflare Pages 上的 <https://backrooms.541887.xyz>（网页版 index.html、APK、EXE 均放这里）。
本仓库是源码开源仓库，不用于分发游戏文件。

## 版权与声明

- 游戏内容源自 Backrooms Wiki（<https://backrooms-wiki.wikidot.com>）的公开设定。
- 源码仅作学习与交流用途；如涉及内容问题请联系作者删除。

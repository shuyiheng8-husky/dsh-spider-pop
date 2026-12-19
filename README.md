# Spider-Pop · 蜘蛛侠复古漫画主题

把 DeepSeek Harness 变成一页铺满画面的复古美式漫画。  
**v6.3.1** · 适配桌面端与手机浏览器（DSH Web）· 素材全部内置，无需联网。

![桌面首页：铺满屏幕的蜘蛛侠复古漫画拼贴](assets/screenshots/desktop-hero.webp)

## 预览

| 桌面首页 | 桌面对话 |
| --- | --- |
| ![桌面首页](assets/screenshots/desktop-hero.webp) | ![桌面对话](assets/screenshots/desktop-chat.webp) |

| 手机首页（DSH Web） | 手机对话（DSH Web） |
| --- | --- |
| ![手机首页](assets/screenshots/mobile-hero.webp) | ![手机对话](assets/screenshots/mobile-chat.webp) |

> 预览中的对话为脱敏后的示意文案，界面为真实运行截图。

## 特性

- **不再有割裂的白块**：首页保留完整蜘蛛侠主视觉；进入对话后，复古封面拼贴从报头铺到两侧、底部与输入区。轨迹页同样使用暖纸画框。
- **会透出插画的暖纸正文**：消息放在半透明奶油色纸卡上，漫画背景隐约透出；用户气泡是金黄色，配粗墨线描边与硬阴影。
- **细节统一**：标签页、标题、输入卡、发送/模型按钮、任务条、会话信息面板、行内代码与代码块都有对应的漫画配色。
- **原生标题栏也铺满**：Windows 桌面版的 Electron 标题栏改为同款暖色点阵纸，系统的最小化/最大化/关闭按钮仍然可用。
- **手机浏览器响应式**：DSH Web 在窄屏把侧栏收成抽屉时，首页顶栏、聊天正文、输入区、轨迹页、抽屉侧栏仍保持同一套主题，无横向页面溢出。
- **纯展示、无额外权限**：一个本地 bundle，只注入样式与装饰 DOM；无网络请求、无遥测、无额外 npm 依赖。

## 安装

需要 DeepSeek Harness `0.3.0-rc.4` 或相近版本（主题使用该版本的界面结构，其他版本见“兼容性”）。

### 从 GitHub 安装

```powershell
git clone https://github.com/shuyiheng8-husky/dsh-spider-pop.git
```

1. 打开 DSH 的 **插件 → 添加插件**。
2. 输入 `dsh-spider-pop` 文件夹的完整路径（其中包含 `package.json`），确认安装。
3. 在插件列表启用 **Spider-Pop**，然后新建会话查看主题。

包是预构建的，不需要运行 `npm install` 或构建命令。也可以只下载仓库 ZIP 并解压，再选择解压目录。

> 已经手动装过旧版 Spider Pop 的话，直接替换文件夹内容即可（同一个插件 id `dsh-spider-pop`，不会产生第二个条目）。不要同时启用两份同 id 皮肤。

### 从插件市场安装

已向 [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) 提交收录申请；审核合并后可在 DSH 插件市场搜索 **Spider-Pop** 一键安装。收录状态以该仓库 PR 为准。

## 在手机上使用

Spider-Pop 的手机适配针对 **手机浏览器里的 DSH Web**，不是官方 DeepSeek 手机 App（独立 App 不加载 DSH 插件）。

1. 在电脑上启动允许局域网访问的 DSH Web，例如 `dsh web --host <电脑的局域网 IPv4> --port 50321 --no-open`（`--host` 需要具体地址，不支持 `0.0.0.0` 这类通配符，具体参数以 `dsh web --help` 为准）。
2. 手机与电脑连接同一可信 Wi-Fi，用手机浏览器打开对应的 `http://<电脑IP>:<端口>` 地址，并按 DSH 的远程连接流程登录。**不要把带登录令牌的链接发给他人，也不要把服务直接暴露到公网。**
3. 启用主题后打开首页或任意对话。窄屏下侧栏会自动变成抽屉；正文卡片会缩小内边距，标题栏与顶栏使用暖色点阵纸，不再出现独立的白色条。

已验证 `390×844`、`360×800`、`430×932` CSS 像素、2× DPR、触摸模拟的 Chromium 渲染：首页 / 对话 / 轨迹页 / 侧栏抽屉均可用，页面 `scrollWidth` 等于视口宽度。**尚未在实体手机上实测**；不同手机浏览器、系统字体缩放或横屏若有偏差，欢迎反馈。

## 兼容性与使用建议

- **已验证**：Windows 桌面版 Harness `0.3.0-rc.4`（热重载与 F5 重载后标题栏主题保留）；DSH Web `0.3.0-rc.4` 的 1440×900、1920×1080、1280×800、1024×720、820×700 桌面/窄视口，以及上述 390/360/430 触摸视口。
- **请使用浅色模式**：主题是一套暖色浅色配色，深色模式未设计。
- **版本依赖**：为了保证不改坏宿主逻辑，样式复用了 `0.3.0-rc.4` 的界面类名；DSH 升级大改界面后可能需要同步更新选择器。
- **Windows 标题栏**只在 Windows 桌面版生效；macOS / Linux 桌面未验证。DSH Web 手机顶栏的暖色纸张已验证。
- **性能**：正文卡片的透底使用 `backdrop-filter`；低端设备若觉得滚动不够顺滑，可关闭该效果（见下）。
- 主页需要登录后才能看到完整主视觉；主题本身不读取、不发送任何会话数据。

## 文件结构

| 路径 | 说明 |
| --- | --- |
| `client.js` | 预构建的浏览器端 bundle（约 4.5 MB，内含样式、模板与全部 base64 插画） |
| `index.js` | Host 空入口（主题只需要客户端表现） |
| `cordis.patch.yml` | DSH bundle 的插入声明 |
| `package.json` | bundle / client / locale / icon 清单，`files` 已列出发布文件 |
| `locale/en.json`、`locale/zh.json` | 插件管理器的英文 / 中文标题与描述 |
| `icon.svg`、`assets/icon-180.png` | 本主题原创的矢量蜘蛛图标与商店展示位图 |
| `assets/screenshots/*.webp` | README / 商店截图 |
| `安装说明.txt`、`SOURCES.txt`、`LICENSE` | 安装说明、素材来源与授权说明 |

## 自定义

编辑 `client.js` 末尾合并进去的样式段（搜索 `Spider-Pop 6.3`）即可调整颜色或关闭效果。例如想关闭正文的半透明模糊：

```css
.pop-stage-host .V4vHZW_column {
  backdrop-filter: none !important;
  background: #fffbf3 !important;
}
```

改完保存即可热重载；如未生效，在 DSH 里重新载入页面。`client.js` 其余部分是打包后的原始主题数据，请勿改动那一大段 base64。

## 已知限制

- 官方 DeepSeek 手机 App 无法加载任何 DSH 皮肤；手机端请使用 DSH Web。
- 窄屏下 DSH 自身会把很长的输入提示、底部统计信息省略显示为 `…`，不影响输入或发送。
- 被 DSH 自身隐藏的旧会话内容仍属于宿主原有行为，与本主题无关。
- 本主题不修改 DSH 的业务逻辑、权限或网络请求。

## 素材与授权 · Artwork notice

- **代码**（插件入口、客户端样式与脚本、`icon.svg`、`assets/icon-180.png`）采用 [MIT License](LICENSE)。
- **漫画插画、角色与封面图像不是 MIT 授权内容**：人物与插画版权归各自权利人所有（Marvel / Sony / Disney 及其他原出处）。本仓库是非官方、非商业的同人主题，与 DeepSeek、Marvel、Sony 无关联，也未获其认可或赞助。底色拼贴图源自 `SOURCES.txt` 所列页面，仅作个人学习与自用展示；若你是权利人并希望下架，请提 Issue。请勿将内含插画用于商业销售或冒充官方产品。
- 截图中的 DSH 界面文字仅作功能预览；示例对话为示意文案，不代表真实用户数据。
- 插件内嵌的图片没有额外联网请求。

---

## English

**Spider-Pop** is a fan-made, full-bleed retro Spider-Man comic theme for DeepSeek Harness (`0.3.0-rc.4` verified). It paints the hero and conversation views, the trajectory view and the Windows caption row, and includes responsive layouts for DSH Web on phone-sized screens. All artwork is embedded; the plugin makes no network requests.

Install: clone this repo and add the folder containing `package.json` through **Plugins → Add plugin**, then enable **Spider-Pop**. Use a light theme. The official DeepSeek mobile app does not load DSH plugins — use DSH Web in a mobile browser. Code and the original icon are MIT-licensed; the embedded comic artwork belongs to its respective rights holders and is included for personal, non-commercial fan use only (see `SOURCES.txt`). Not affiliated with or endorsed by DeepSeek, Marvel, Sony or Disney.

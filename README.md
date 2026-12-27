# 实况工坊 · 视频转 iPhone 实况照片

一个**零依赖、纯前端**的网页工具：在 iPhone Safari 里选一段视频，本机生成一对
`JPG + MOV` 的苹果实况照片（Live Photo）文件，通过 iOS 分享面板「存储 2 项」存回相册。
页面核心只有 `index.html`；另附 PWA manifest、service worker 和主屏幕图标，可「添加到主屏幕」全屏使用。

不是 GIF。实况照片不是单个文件，而是**一张 JPG 和一段 MOV 靠同一个 UUID 配成的一对**。
本工具会把配对所需的三样东西都写进去：

- JPEG 的 EXIF → Apple MakerNote → tag `0x0011`（AssetIdentifier）= UUID
- MOV 的 `moov/meta` → `com.apple.quicktime.content.identifier` = 同一个 UUID
- MOV 的 `mebx` 时间元数据轨 → `com.apple.quicktime.still-image-time`（封面帧时刻）

视频流逐字节复制，**不重编码**（支持 H.264 / HEVC 的 MP4 / MOV）；封面帧由 `<canvas>` 截取。

## 文件

```
index.html               ← 全部 UI、样式、JS、Live Photo 二进制写入代码
manifest.webmanifest      ← PWA manifest（name / standalone / icons）
sw.js                     ← service worker（network-first 缓存，可离线）
icons/apple-touch-icon.png  180×180
icons/icon-192.png           192×192
icons/icon-512.png           512×512
.nojekyll                ← 告诉 GitHub Pages 不要用 Jekyll
README.md
LICENSE-livephoto.txt
```

把这些文件按**相同的目录结构**放在仓库根目录（`icons/` 要保留为文件夹）。
`live-photo-studio-github.zip` 是以上全部文件的压缩包：解压后直接得到仓库根目录的内容（没有外层文件夹）。
`index.html` 可以直接双击在桌面浏览器预览；要**在 iPhone 上使用「保存到相册」**，
必须部署到 HTTPS（GitHub Pages 即可）并用 Safari 打开——Web Share API 与文件分享要求安全上下文。

## 部署到 GitHub Pages（两种方式，选一种）

### 方式 A · 网页上传（不用装 Git）

1. 登录 GitHub → 右上角 **＋ → New repository** → 名字如 `live-photo-studio` → **Public** → Create。
2. 在空仓库页点 **Add file → Upload files**，把本目录里的所有文件/文件夹（`index.html`、
   `manifest.webmanifest`、`sw.js`、`.nojekyll`、`icons/`、`README.md`、`LICENSE-livephoto.txt`）拖进去。
   （网页上传支持拖文件夹，目录结构会保留。）→ Commit changes。
3. 仓库 → **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` → **Save**
4. 等 1–2 分钟，用 iPhone Safari 打开 `https://<你的用户名>.github.io/<仓库名>/`。

### 方式 B · 命令行 Git

```bash
cd <这个文件夹>
git init
git add .
git commit -m "Add 实况工坊 · 视频转 iPhone 实况照片"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后到仓库 **Settings → Pages** 选择 `main` / `(root)` 保存。

### 添加到主屏幕（PWA）

在 iPhone **Safari** 打开页面 → 底部「分享」图标 → 滑下去选「添加到主屏幕」→ 添加。
之后从主屏幕图标进入会是全屏独立窗口（`apple-mobile-web-app-capable` + `manifest.webmanifest` 的 `display: standalone`）。
`sw.js` 会让页面在第一次打开后可以离线使用；更新网页后若仍看到旧缓存，改 `sw.js` 里的 `CACHE` 版本号即可。

本地调试可用 `python3 -m http.server 8000`（手机访问电脑 IP 时不是 HTTPS，文件分享可能不可用）。
不要用 `file://` 打开，Web Share / 剪贴板等 API 不可用。

## iPhone 上怎么用

1. **选择视频**（`<input type="file" accept="video/*">`）：从「照片」或「文件」选一段 MP4 / MOV。
2. **调整**：拖动时间轴/滑杆挑选「封面帧」（相册静止时显示的帧），或点「用中间帧」。
3. **生成实况照片** → 进度环（可取消）→ 成功页「按住预览」。
4. 点 **保存到相册** → 弹出 iOS 分享面板 → 选 **存储 2 项 / Save 2 Items**。
   iOS 收到 JPG + MOV 两个文件后，会按内部 UUID 把它们合并成一张可长按的实况照片。
5. 回到「照片」App，等 iCloud 把视频部分下载下来，长按照片，左上角应显示 LIVE 并可动。

> ⚠️ 网页无法申请「照片」写入权限，也不能直接调用 PhotoKit。iOS 的分享面板是唯一入口。
> 如果只看到一张静态照片：删掉，重来，确认选了「存储 2 项」；换 Safari 再试（部分 App 内嵌浏览器不支持文件分享）。
> 也可以用「下载 .pvt.zip / .livp」作为传输备份，它们不是一键导入相册的保证。

## 功能

- 三步流程：选择 → 调整 → 导出；iOS 风格，浅色/深色自动适配，安全区适配
- 选择视频：显示文件名、分辨率、时长、大小、编码（H.264 / HEVC）
- 封面帧：时间轴缩略图 + 0.05 秒步进滑杆 + 「用中间帧」
- 无损：H.264 / HEVC 视频流与音轨直接复制，不重新编码
- 生成进度环 + 取消
- 结果：按住预览（按住播放、松手回到封面）、时长/分辨率/大小、配对 ID
- 保存：`navigator.share({files})`（分享面板 存储 2 项）、`.pvt.zip`、`.livp`
- 历史记录：IndexedDB 本地保存最近 10 条（缩略图、参数、Blob），可单条删除/清空
- 隐私：单文件、无网络请求、无统计、无第三方脚本；视频只在内存里处理
- 大小护栏：>10 秒禁生成并提示；>3 秒给建议；画布面积上限 16M 像素（4K 也够）
- 错误提示：HEVC / 容器 / 读取失败等中文错误

## 已知限制（honest limits）

- 输入必须是 MP4/MOV 且视频编码为 H.264（`avc1`）或 HEVC（`hvc1`）。WebM / VP9 / AV1 不支持。
- 浏览器必须能解码该视频来截「封面帧」（iPhone Safari 的 HEVC 硬件解码一般没问题）。
- **不提供裁剪**：请先在「照片」里把视频修到 1–3 秒（最长 10 秒）。实况照片本来就是 3 秒左右的东西。
- 不写 HEIC 封面，只写 JPEG 封面（最通用）。不写 HEVC 帧内封面。
- 视频完整复制，文件大小约等于源文件；不做压缩。
- 能不能被「照片」识别为实况，最终取决于 iOS 版本与 Files/分享面板的导入路径；已按公开的
  Live Photo 文件结构（AssetIdentifier + content.identifier + still-image-time）写入，但本仓库**没有在真实 iPhone 上做自动化验证**。
- 部分 iOS 内嵌浏览器（微信、Google App 等）会把 `navigator.share({files})` 的「存储 2 项」藏掉；
  请用 Safari 打开，或先用 `.pvt.zip` 备份。
- `.pvt.zip` 解压出来是 `xxx.pvt/` 文件夹，含 `xxx.JPG`、`xxx.MOV`、`metadata.plist`。不同 App 的导入支持不一样。
- 没有服务器端，`.pvt.zip` 不是“一键导入”的保证。

## 它是怎么实现的（给改代码的人）

`index.html` 内有两段 `<script>`：

1. `LivePhotoMaker`：从 [efella/LivePhoto](https://github.com/efella/LivePhoto) 的 `web/livephoto.js`
   （MIT）改写的纯 Uint8Array 工具：
   - `readVideoInfo(bytes)`：解析 MP4/MOV，读 duration / timescale / codec / videoTrackId
   - `buildLiveMov(bytes, opts)`：把原 `moov` 搬到最后，给每个 `trak` 的 `stco/co64` 补差值；
     写 `moov/meta`（`mdta` keys + `ilst`）；追加一条 `mebx` 的 `still-image-time` 元数据轨
   - `addLivePhotoExif(jpegBytes, contentId)`：写 APP1 Exif + Apple MakerNote（tag `0x0011`，1568 字节对齐）
2. UI 控制器：状态机、`<video>` 抽帧、进度、分享、IndexedDB 历史、手写 STORE ZIP（CRC32 + 中央目录）、
   `navigator.share` 文件分享与 `.pvt.zip` / `.livp` 打包。

关键点：

- `still-image-time` 的 edit list 把唯一一个 sample 定在 `stillTime`，这就是封面帧对应的时刻；
- 改 `moov` 长度后必须给所有 `stco/co64` 的偏移加 delta（否则文件能打开但 seek/导入失败）；
- 屏幕上的「按住预览」是 `<video>` 模拟，不是系统实况；真正的合并只发生在相册导入时。

## 验收清单（建议在真机）

- [ ] iPhone Safari 打开 GitHub Pages 链接
- [ ] 选 3 秒 1080p（HEVC 或 H.264）视频 → 缩略图时间轴正常
- [ ] 拖时间轴 → 预览跳到对应帧 →「生成实况照片」有进度、可取消
- [ ] 结果页「按住预览」能播视频，松手回到封面
- [ ]「保存到相册」→ 分享面板出现「存储 2 项」→ 回照片 App 长按照片能播
- [ ] 10 秒以上被阻止并给提示（先在相册裁剪）
- [ ] 深色 / 浅色模式、横竖屏正常
- [ ] 「最近生成」保存最后 10 条，可删除

## 许可 / 署名

- UI / 交互 / 打包代码：本仓库原创。
- Live Photo 二进制布局部分：改编自
  [efella/LivePhoto](https://github.com/efella/LivePhoto) `web/livephoto.js`（MIT），见 `LICENSE-livephoto.txt`。
- 参考：[Apple Live Photo format notes](https://videotolive.app/specs/apple-live-photo-format/)、
  [leolovehua/livephoto-kit](https://github.com/leolovehua/livephoto-kit)。
- 与 Apple 无关联。

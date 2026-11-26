# 🎄 Grand Luxury Tree

抖音上那棵「赛博粒子圣诞树」——**黑金配色、几千颗粒子、隔空手势控制**的 3D 圣诞树。

原项目：[electronicminer/gesture-Christmas_tree-3d_with_photo](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo)（作者 wp / electronicminer，MIT）

![preview](preview.png)

## 在线访问

👉 **https://wyu239704-alt.github.io/grand-luxury-tree/**

电脑、手机、平板都能直接开。**首屏只拉 13 个请求**（three.js + 4 个 addon + 字体），3–5 秒进画面。

## 和原版的三个区别

### 1. 零 CDN（原版全部外链，国内经常白屏）

| 依赖 | 原版 | 本版 |
| --- | --- | --- |
| three.js 0.160.0 + 4 个 addon | jsDelivr | `vendor/three/` |
| MediaPipe tasks-vision + WASM | jsDelivr | `vendor/mediapipe/` |
| 手势模型 `hand_landmarker.task` | storage.googleapis.com | `models/` |
| 字体 Cinzel | Google Fonts | `fonts/` |
| FontAwesome | cdnjs | 已移除 |
| 访问统计 busuanzi / mapmyvisitors | 第三方 | 已移除 |

实测 250 → 13 个网络请求，外部域名 0。

### 2. 修掉原版的首屏性能坑

原版 `CONFIG.preload.autoScanLocal` 会去扫 `./images/(1..200).jpg` 和 `.png`，**400 个必然 404 的请求**，把首屏拖到 30 秒以上。本版关掉自动扫描（`autoScanLocal: false`），改用右上角 **SELECT FOLDER / SELECT FILES** 手动选照片。

### 3. 移动端适配

原版 `h1 { font-size: 8vw; max-size: 56px }` 里 `max-size` 不是合法 CSS，手机上标题会撑出屏幕；`.controls-wrapper` 也会溢出。本版用 `min(5vw, 56px)` + 相对字距，并加 `@media (max-width: 767px)` 收窄右上按钮组、隐藏提示行。

## 怎么玩

### 手势模式（需要摄像头）
点右上角 **ENABLE GESTURE**，允许摄像头权限：

- 🖐️ **张开手掌** — 树炸开成星云，左右移动手掌转视角
- ✊ **握紧拳头** — 粒子重新聚合成圣诞树
- 🤏 **捏合手指** — 随机抓一张照片放大到眼前

> 手势是**懒加载**的：只有你点 ENABLE GESTURE 才会去拉 8.7 MB WASM + 7.8 MB 模型，不影响首屏。
> 摄像头只在 `https://` 或 `localhost` 下可用，Pages 是 HTTPS，没问题。

### 鼠标 / 触屏
- 左键拖拽旋转，滚轮缩放
- 点照片放大
- **S** 键切换统计面板（已精简为空面板）
- **H** 键隐藏所有 UI，方便截图录屏

### 挂自己的照片
点右上角 **SELECT FOLDER** 或 **SELECT FILES**，选自己的照片，它们会变成带金框的拍立得飘在树周围。

## 本地跑

因为用了 ES Modules 和摄像头权限，**不能直接双击 index.html**（会被 CORS 拦），必须起个本地服务器：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 目录

```
index.html                        页面本身（45 KB，逻辑全在这）
vendor/three/                     three.js 0.160.0 + EffectComposer / UnrealBloomPass / RoomEnvironment
vendor/mediapipe/                 tasks-vision 0.10.3 + SIMD / 非 SIMD 两套 WASM
models/hand_landmarker.task       手势识别模型（7.8 MB，懒加载）
fonts/                            Cinzel 400/700 拉丁字符集
```

## 许可

跟随原项目 MIT。原作者：wp / electronicminer。
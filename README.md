# 🎄 Grand Luxury Tree

抖音上那棵「赛博粒子圣诞树」——**黑金配色、几千颗粒子、隔空手势控制**的 3D 圣诞树。

原项目：[electronicminer/gesture-Christmas_tree-3d_with_photo](https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo)（作者 wp / electronicminer，MIT）

![preview](preview.png)

## 在线访问

👉 **https://wyu239704-alt.github.io/grand-luxury-tree/**

电脑、手机、平板都能直接开。**首次加载约 20–26 MB**（3D 引擎 + MediaPipe 手势模型都在仓库里），耐心等几秒。

## 这个版本做了什么（和原版的区别）

原版把 three.js、MediaPipe、手势模型全挂在 jsDelivr / Google Fonts / storage.googleapis.com 上，国内经常卡住或直接加载失败，手势功能基本用不了。这一版全部本地化：

| 依赖 | 原版 | 本版 |
| --- | --- | --- |
| three.js 0.160.0 + 4 个 addon | jsDelivr | `vendor/three/` |
| MediaPipe tasks-vision + WASM | jsDelivr | `vendor/mediapipe/` |
| 手势模型 `hand_landmarker.task` | storage.googleapis.com | `models/` |
| 字体 Cinzel | Google Fonts | `fonts/`（woff2） |
| FontAwesome | cdnjs | 已移除（只用于统计图标） |
| 访问统计 busuanzi / mapmyvisitors | 第三方 | 已移除 |

结果：**零外部请求**，断网也能跑（本地服务器起得来就行）。

## 怎么玩

### 手势模式（需要摄像头）
点右上角 **ENABLE GESTURE**，允许摄像头权限：

- 🖐️ **张开手掌** — 树炸开成星云，左右移动手掌转视角
- ✊ **握紧拳头** — 粒子重新聚合成圣诞树
- 🤏 **捏合手指** — 随机抓一张照片放大到眼前

> 摄像头只在 `https://` 或 `localhost` 下可用。GitHub Pages 是 HTTPS，没问题。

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
index.html                        页面本身（35 KB，逻辑全在这）
vendor/three/                     three.js 0.160.0 + EffectComposer / UnrealBloomPass / RoomEnvironment
vendor/mediapipe/                 tasks-vision 0.10.3 + SIMD / 非 SIMD 两套 WASM
models/hand_landmarker.task       手势识别模型（7.8 MB）
fonts/                            Cinzel 400/700 拉丁字符集
```

## 许可

跟随原项目 MIT。原作者：wp / electronicminer。

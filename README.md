# Game Programming with Three.js

[![Deploy GitHub Pages](https://github.com/YuYeh/GameProgramming/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/YuYeh/GameProgramming/actions/workflows/deploy-pages.yml)

以 **Three.js / WebGL** 開發的 3D 遊戲程式設計與互動圖學作品，涵蓋路徑插值、車輛與多視角控制、彈性碰撞物理、骨架關鍵影格動畫、逆向運動學、MD2 角色控制與 AI 轉向演算法。

[作品集首頁（GitHub Pages）](https://yuyeh.github.io/GameProgramming/)

---

## 技術重點

* **3D 模型載入與路徑運動**：以 `MTLLoader` / `OBJLoader` 載入並正規化外部模型（`unitize()`），結合直線與圓弧軌道的線性位置插值（Lerp）與四元數球面插值（SLERP）呈現平滑行進與轉向。
* **車輛控制與多視角渲染**：手工建立車輛與道路場景，實作 Billboard 看板樹朝向計算、鍵盤加減速與轉向控制，以及全域與第三人稱雙鏡頭即時切換。
* **2D/3D 碰撞物理與音效互動**：實作圓盤與邊界、動態障礙物間的彈性碰撞判定與位置修正，並搭配動態 `PointLight` 與 Web Audio 碰撞音效／背景音樂同步。
* **骨架動畫與逆向運動學**：實作層級式骨架模型、多組關鍵影格插值、dat.GUI 關節即時調控與 `Gyroscope` 視角鎖定；另以 `ExtrudeGeometry` 建立 3DOF 機械手臂並套用 CCD 逆向運動學追蹤目標。
* **角色控制與 AI 轉向行為**：整合 MD2 頂點變形動畫、階梯平台高度與拾取判定；實作 Steering Behaviors（Seek、Arrival、障礙物迴避）與 ES Modules 多代理人競爭機制。

---

## 作品列表

| 作品與連結 | 核心技術 | 操作方式 | 預覽 |
| :--- | :--- | :--- | :---: |
| [**Three.js Primer**](https://yuyeh.github.io/GameProgramming/Thomas.html) | OBJ/MTL 模型載入與正規化、橢圓軌道生成、Lerp 位置與 SLERP 四元數插值 | 滑鼠拖曳旋轉視角、滾輪縮放 | <img src="gifs/Thomas.gif" width="220" alt="Three.js Primer"> |
| [**Drive, Viewport**](https://yuyeh.github.io/GameProgramming/Drive.html) | 自建車輛與道路場景、Billboard 樹木、第一/第三人稱視角切換 | `Home` 啟動/暫停、`↑`/`↓` 加速與倒車、`←`/`→` 轉向、`Space` 煞車、`Enter` 切視角 | <img src="gifs/Drive.gif" width="220" alt="Drive, Viewport"> |
| [**Game Physics**](https://yuyeh.github.io/GameProgramming/GamePhysics.html) | 圓盤與邊界/移動障礙物彈性碰撞、動態點光源、背景音樂與碰撞音效 | 點擊 `Play` 切換背景音樂，滑鼠拖曳調整視角 | <img src="gifs/GamePhysics.gif" width="220" alt="Game Physics"> |
| [**Keyframe Animation**](https://yuyeh.github.io/GameProgramming/KeyframeAnimation.html) | 層級骨架建模、多組關鍵影格插值、dat.GUI 姿態控制、Gyroscope 相機 | 點擊 `Play` 播放舞蹈動畫、`Using GYRO` 切換視角，右上角面板可手動微調關節 | <img src="gifs/KeyframeAnimation.gif" width="220" alt="Keyframe Animation"> |
| [**3DOF Arm**](https://yuyeh.github.io/GameProgramming/3DOFArm.html) | `ExtrudeGeometry` 機構建模、正向運動學（FK）、CCD 逆向運動學追蹤 | 自動追蹤圓周目標，滑鼠拖曳旋轉視角觀察 | <img src="gifs/3DOFArm.gif" width="220" alt="3DOF Arm"> |
| [**MD2 Character**](https://yuyeh.github.io/GameProgramming/MD2.html) | MD2 角色動畫載入、階梯平台高度與碰撞偵測、物件拾取與音效 | `WASD` 或方向鍵移動、`Space` 跳躍、`X` 翻滾拾取、`C` 蹲下、`Ctrl` 攻擊、`Pause` 控制音樂 | <img src="gifs/MD2.gif" width="220" alt="MD2 Character"> |
| [**Steer**](https://yuyeh.github.io/GameProgramming/Steer.html) | Steering Behaviors（Seek、Arrival、障礙物迴避）與計時結算 | 自動尋路收集目標並閃避障礙，滑鼠拖曳旋轉視角 | <img src="gifs/Steer.gif" width="220" alt="Steer"> |
| [**Steer, Class**](https://yuyeh.github.io/GameProgramming/SteerClass/SteerClass.html) | ES Module 類別封裝、雙代理人目標競爭與即時記分系統 | 雙代理人自動競爭收集目標，滑鼠拖曳旋轉視角 | <img src="gifs/Steer_class.gif" width="220" alt="Steer, Class"> |

---

## Roadmap

- [x] 修復各作品頁面失效的 Three.js 外部 CDN 連結
- [x] 裁切瀏覽器網址列並壓縮預覽 GIF 至 5 MB 以內，改善載入速度
- [x] 重構作品集首頁卡片版面並為各互動子頁加上返回首頁導覽
- [ ] 統一各作品 Three.js 版本，並將核心邏輯抽離封裝為 ES Modules
- [ ] 將大型 OBJ 模型（如 `aztec-ring-2.obj`、`model.obj`）轉為壓縮 `.glb` 以提升載入速度

---

## 聯絡方式

* **GitHub**：[YuYeh](https://github.com/YuYeh)
* **Email**：[kevinyytsai12@gmail.com](mailto:kevinyytsai12@gmail.com)

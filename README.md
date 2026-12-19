# 靜音堂一號店參觀體驗

可走動的 3D 音遊店參觀體驗（Three.js / WebGL），依店面平面圖與實拍建模：夜間店外招牌、店內機台、櫃檯、休息區、廁所動線。

## 遊玩

用任何靜態伺服器開啟 `index.html` 即可（例如 `npx serve .` 後開瀏覽器）。
直接用 `file://` 開啟可能因瀏覽器安全限制載入不了模型。

- 電腦：WASD 移動、滑鼠拖曳轉鏡頭、E 互動、M 全圖
- 手機：虛擬搖桿移動、跑／跳按鈕、點 E 提示互動

## 結構

- `index.html` — 場景與遊戲邏輯（Three.js 程式生成幾何）
- `assets/three.min.js`、`assets/gltf-loader.js` — Three.js 與 GLTFLoader
- `assets/*.glb.b64` — Blender 建模的 GLB 模型（miamia 機台、人物），以 base64 文字存放，載入時解碼

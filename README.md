# 靜音堂一號店參觀體驗

可走動的 3D 音遊店參觀體驗（Three.js / WebGL），依店面平面圖與實拍建模：夜間店外招牌、店內機台、L 型櫃檯、休息區、廁所動線。

目前版本：**v11 全模型換裝版**（自動上傳）。店面約 32×36 格（1 方格 = 1 塊地磚 ≈ 0.6 公尺，往東延伸），廁所走道寬 2.5 格，舞蹈區入口為南牆西段缺口。

## 遊玩

GitHub Pages 或任何靜態伺服器開啟 `index.html` 即可（例如 `npx serve .` 後開瀏覽器）。
直接用 `file://` 開啟可能因瀏覽器安全限制載入不了模型。

- 電腦：WASD 移動、滑鼠拖曳轉鏡頭、滾輪縮放、E 互動、M 全圖（畫面無觸控按鈕）
- 手機：虛擬搖桿移動、跑／跳按鈕、雙指縮放、點 E 提示互動

## 結構

- `index.html` — 場景與遊戲邏輯
- `assets/three.min.js`、`assets/gltf-loader.js` — Three.js 與 GLTFLoader（含 MeshoptDecoder）
- `assets/*.glb.b64` — Blender MCP 建模模型（12 項機台/招牌/櫃檯高面數與 LOD、miamia、人物、32 類道具 prop-*、32 類道具 prop-*、32 類道具 prop-*、32 類道具 prop-*），以 base64 文字存放，載入時解碼；`miamia-web-plain.glb.b64.1/.2` 為無壓縮備援版分片

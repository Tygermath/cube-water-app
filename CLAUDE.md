# 穿孔立方容器注水實驗（cube-water-app）

NDM1B Ch13 *Try It Yourself 15*：20 cm 正方體容器內固定一個 4 × 10 × 20 cm 柱體，可旋轉容器、注水到溢出、暫停時間觀察水的形狀。

- 線上：<https://tygermath.github.io/cube-water-app/>
- repo：`Tygermath/cube-water-app`（公開，GitHub Pages）
- 結構：單一 `index.html`；Three.js r128 由 CDN 載入。
- 語言：English / 中文，選擇記在 localStorage `cubeLang`。
- 「隱藏中央柱體」勾選框（`#hideBox`）只藏柱體（`cub`、`cubEdges`），容器保留（2026-12-07 改，原本連容器一起藏）。

- 觀察角度按鈕（`.views`，2026-12-09）：浮在 3D 舞台（`#stage`）左下角（半透明底），「拖曳旋轉」提示移到右下；右側面板的「觀察角度」區只剩勾選框。2×2 小按鈕（兩欄 48px、高 38px），排法同 `Archimedes` 的三視圖視窗：Top、Bird's Eye〔虛線框〕／Front、Right。Top/Front/Right 只有文字（中文為俯視／前視／右視，不加「圖」）；Bird's Eye（`#btnIso`）只有長方體線稿圖示，`applyLang()` 設定提示文字 `title`／`aria-label` = `vIso`＋`reset`（「Bird's Eye View (Reset)」／「鳥瞰圖 (重設)」）。沒有獨立的重設按鈕，按 Bird's Eye 就會回鳥瞰、恢復縮放（`camDist=CAM0`）並關自動旋轉。
- 本機用 `python -m http.server` 預覽時中文會亂碼（`index.html` 沒有 `<meta charset>`，GitHub Pages 有送 utf-8 所以線上正常）。

## 與其他 app 同步
- 觀察角度按鈕的排法、大小、圖示、提示文字與位置（浮在 3D 畫面左下）和 `Archimedes` 三視圖視窗一致，改一邊要同時改另一邊。

## 維護
- 在本資料夾 commit/push（`main`），GitHub Pages 會自動更新。
- 改完先在瀏覽器實際打開確認，再推送。
- 雙語 app：顯示文字中英都要一起改。

## 待辦
- （目前沒有）

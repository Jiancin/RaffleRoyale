# ⚔️ Fate Arena: 3D Battle Raffle (命運決鬥場)

👉 **[線上立即體驗 (Live Demo)](https://jiancin.github.io/RaffleRoyale/)**

一個結合中世紀奇幻風格與 3D 自動戰鬥 AI 的遊戲化抽獎系統。輸入參賽者名單，讓他們化身為 12 種傳奇職業，在 3D 競技場中決一死戰，最後存活的勇者即為中獎者！

## ✨ 核心特色 (Features)

* **🎮 3D 沉浸式視覺**：使用 Three.js 打造 3D 競技場、角色剛體碰撞推開，以及包含光劍、爆炸、雷擊等戰鬥特效。
* **🤖 職業 AI 戰鬥系統**：
  * **刺客**：優先收割全場殘血目標。
  * **戰士**：鎖定最近的敵人死鬥。
  * **法師/遠程**：精準狙擊低血量軟皮職業。
  * **仇恨反擊機制**：受到攻擊時，高機率轉移目標進行反擊。
  * **戰術走位與閃避**：各職業具備獨特的閃避機率，並在冷卻期間進行環繞滑步 (Strafing)。
* **📝 靈活名單管理**：支援單筆輸入、TXT/CSV 拖曳匯入、一鍵剔除重複，以及內建測試名單。
* **📱 全面響應式 (RWD)**：完美支援手機、平板與桌機，行動裝置具備收合面板與全螢幕沉浸戰鬥視角。
* **🎵 動態合成音效**：無需外部音檔，透過 Web Audio API 即時運算生成揮砍、魔法與勝利音效。

## 🚀 快速開始 (Quick Start)

本專案為純前端應用程式，無需編譯或安裝任何伺服器環境。

1. `Clone` 或下載此儲存庫至本地端。
2. 使用任何現代瀏覽器直接開啟 `index.html`。
3. 在左側控制面板輸入參賽人員名單。
4. 點擊 **「隨機降臨．開啟決鬥」** 開始抽獎！

## 🛠️ 技術棧 (Tech Stack)

* **Core**: HTML5, Vanilla JavaScript (ES6+)
* **3D Engine**: [Three.js](https://threejs.org/) (r128)
* **Styling**: [Tailwind CSS](https://tailwindcss.com/) (CDN)
* **Assets**: FontAwesome 6, Google Fonts (Cinzel, Noto Serif TC)

## 🎯 運作邏輯 (How It Works)

1. **資料讀取**：解析使用者輸入的名單陣列。
2. **職業分配**：隨機賦予參賽者 12 種不同屬性（血量、跑速、射程、技能組合）的職業。
3. **戰鬥迴圈**：使用 `requestAnimationFrame` 進行每幀運算，包含尋敵、CD 計算、距離判定與傷害扣減。
4. **勝負判定**：當場上僅存一名角色時，自動結束運算並彈出中獎者視窗。

## 📄 授權條款 (License)

本專案採用 [MIT License](LICENSE) 授權。
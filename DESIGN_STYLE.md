# 🌲 雲杉長青 (CEDAR PARTNERED) 品牌設計風格與視覺規範書
# Style Specification: Cyber-Naturalism & Dark Glassmorphism Bento Grid

> **品牌識別定位**：Evergreen Technology Partnership for Multi-Cloud & AI Era  
> **風格核心定義**：**賽博自然主義 × 暗黑玻璃便當盒 (Cyber-Naturalism & Dark Glassmorphism Bento Grid)**  
> **複合意象**：結合「新中式金石底蘊」與「任務控制中心即時遙測 (Mission-Control Telemetry)」。

---

## 🏛️ 1. 設計哲學與核心意象 (Core Philosophy)

本設計風格旨在打破歐美傳統高科技網頁「過度冰冷機械感」或「輕浮漸層玩具感」，建構一套能同時承載**頂級架構師嚴謹紀律**與**長青人文底蘊**的沉浸式視覺系統：

1. **樹木生長與分散式網路的同構隱喻 (Organic Computing)**：
   - 自然界的「雪松根系、主幹、樹冠」，對應數位世界的「製造業 AIoT 底座、六朵雲高可用主幹、ISO 42001 可信任 AI 樹冠」。
2. **頂級任務控制中心的工程硬核 (Mission-Control Engineering)**：
   - 拋棄死板空洞的形容詞，以等寬字體（JetBrains Mono）、跳動的實時延遲（Latency）、SLA 指標、終端機審計日誌與混沌容災沙盒展現技術底氣。
3. **新中式金石筆意的長青底蘊 (New-Chinese Heritage Tech)**：
   - 行草飛白、金屬浮雕與 2700K 暖金背光，傳遞歷經 27 年風雪考驗、破框而出的基業長青承諾。

---

## 🎨 2. 色彩調色盤與 Design Tokens (Color Palette)

### 2.1 底色層：黑曜岩與深邃暗夜 (Obsidian Deep Dark)
* **Obsidian 950 (`#020617`)**：全局主背景，消除視覺雜訊，營造深邃、沉穩、夜間專注空間。
* **Obsidian 900 (`#0b1120`)**：次級區塊底色、導覽列底色。
* **Obsidian 850 (`#0f172a`)**：卡片半透明基底色。
* **Obsidian 800 (`#1e293b`)**：邊框、分隔線、滾動條軌道色。

### 2.2 主品牌色：雪松翡翠綠 (Cedar Evergreen Accent)
* **Cedar 500 (`#10b981`)** / **Cedar 400 (`#34d399`)**：
  * 象徵：生命力、長青不朽、健康正常運行的系統心跳。
  * 應用：主 CTA 按鈕漸層、健康指標燈號（Healthy）、SLA 100% 數字高亮、關鍵文字漸層。
  * 陰影光暈：`box-shadow: 0 0 35px -5px rgba(16, 185, 129, 0.35)`。

### 2.3 科技副色：電馭青藍 (Neon Cyan & Blue)
* **Neon Cyan (`#06b6d4`)** / **Cyan 400 (`#22d3ee`)**：
  * 象徵：多雲分散式網路、Kubernetes 容器叢集、算力流動。
  * 應用：神經網絡畫布連線、架構拓撲節點、AI 運算指標。
  * 陰影光暈：`box-shadow: 0 0 35px -5px rgba(6, 182, 212, 0.35)`。

### 2.4 人文金石色：金匾暖金與金箔琥珀 (Heritage Amber & Gold)
* **Amber 400 (`#fbbf24`)** / **Amber 500 (`#f59e0b`)** / **Amber 600 (`#d97706`)**：
  * 象徵：新中式金匾、2700K 暖金燈暈、FinOps 財務價值、國際合規證照。
  * 應用：書法金匾預覽、FinOps 節省金額高亮、ISO 42001 審計徽章。
  * 陰影光暈：`box-shadow: 0 0 35px -5px rgba(245, 158, 11, 0.35)`。

### 2.5 警報與演練色：混沌緋紅 (Chaos Crimson)
* **Red 500 (`#ef4444`)** / **Red 950 (`#450a0a`)**：
  * 應用：節點斷線故障模擬（Fault Triggered）、傳統脆弱架構缺點對比、安全性警報。

---

## 🔤 3. 字體排印系統 (Typography Tension)

建立「現代人文無襯線」與「硬核工程等寬」的張力對比：

| 角色 | 字型家族 (Font Family) | 適用範圍 | 視覺感受 |
| :--- | :--- | :--- | :--- |
| **主視覺大標題** | `Outfit`, `Noto Sans TC`, `sans-serif` | Hero H1、區塊標題、品牌中文字 | 大氣、現代、極具辨識度 |
| **正文內容與說明** | `Inter`, `Noto Sans TC`, `Noto Sans JP` | 敘述段落、功能清單、表單內容 | 清晰易讀、多語系字重平衡 |
| **工程遙測與數值** | `JetBrains Mono`, `monospace` | 延遲數值 (ms)、節點代號、SLA%、終端機日誌、SHA-256 哈希 | 極客、嚴謹、權威、任務控制感 |

---

## 📐 4. 介面結構與組件規範 (Component Architecture)

### 4.1 暗黑玻璃便當盒 (Dark Bento Grid & Glassmorphism)
* **卡片本體**：
  ```css
  background: rgba(15, 23, 42, 0.75);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 1.5rem (24px);
  ```
* **懸停微互動 (Hover Micro-interaction)**：
  - 邊框提亮至綠/青/金色；
  - 上浮 3px（`transform: translateY(-3px)`）；
  - 泛起柔和外發光（`glow shadow`）與內高光（`inset 0 1px 1px rgba(255,255,255,0.15)`）。

### 4.2 背景動態網格與神經樹 (Dynamic Ambient Backdrop)
* **40px 幾何網格紋理**（`linear-gradient` 3% 白線）。
* **HTML5 Canvas 神經樹畫布**：50 個綠青雙色動態節點，相互靠近時自動生成 140px 連線分支，自適應視窗縮放。
* **環境氛圍光暈 (Ambient Glows)**：在頁面左上、右下與中央佈置 3 處大半徑徑向模糊光球（綠、青、琥珀），打破純黑沈悶感。

### 4.3 實時遙測與任務控制台 (Mission-Control Telemetry)
* **六雲節點狀態卡**：即時跳動的 Latency 數值、負載百分比、流量權重條與閃爍心跳燈。
* **混沌工程沙盒 (Chaos Engineering Sandbox)**：提供互動演練按鈕，即刻模擬節點失效與 86ms 跨雲自動漂移。
* **DevSecOps & AISDLC 實時滾動終端機**：深色控制台，定時注入 ISO 42001 檢驗、FinOps 套利與安全日誌，支援暫停、清空與警報測試。

### 4.4 觸覺微音效反饋 (Web Audio Haptic Feedback)
* 不載入任何外部音效檔案，純由原生 `AudioContext` 動態合成音頻震盪：
  * **點擊音 (Click)**：900Hz 快速衰減的正弦波（40ms），輕盈清脆。
  * **切換音 (Toggle)**：500Hz ➔ 750Hz 雙階三角波（60ms）。
  * **警報音 (Alert)**：320Hz ➔ 640Hz 鋸齒波，模擬雷達警報。
  * **成功音 (Success)**：C-E-G 三和音階平滑琶音。

---

## 💼 5. 傳遞給 C-Level / 決策層的心理認知

| 設計元素 | 視覺語彙 | 建立之心理感受 |
| :--- | :--- | :--- |
| **黑曜岩極黑底色** | 深沉、無邊際、抗干擾 | **穩固度 (Stability)**：企業級系統底座堅若磐石，非浮誇消費級外包網站。 |
| **即時遙測與日誌** | 數值跳動、終端機代碼、心跳燈 | **透明度 (Transparency)**：數據透明、合規可審計、杜絕黑箱與空口承諾。 |
| **雪松年輪與金匾** | 行草飛白、暖金背光、扎根隱喻 | **信賴感 (Trust & Heritage)**：擁有 27 年實戰經驗沈澱，是願意共擔風險的長期技術夥伴。 |
| **Bento 便當盒網格** | 模組化切分、高資訊密度 | **掌控力 (Executive Control)**：全局掌控力強，複雜多雲與 AI 架構治理得井井有條。 |

---

*規格版本：v2.8 (2026)*  
*所屬專案：雲杉長青 | CEDAR PARTNERED (Howard Liao Ph.D.)*

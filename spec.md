# 履歷型 Portfolio 網站 - 技術規格書

## 1. 專案概述
- **目標**：建立 AI 工程師履歷作品集網站，可部署到 GitHub Pages
- **風格**：Apple Liquid Glass 設計風格（磨砂玻璃效果、圓角、漸變、模糊背景）
- **技術棧**：HTML + 內嵌 CSS + Vanilla JS（無框架、無打包工具）
- **響應式**：完全支援手機和桌面瀏覽

---

## 2. 視覺設計規範

### 2.1 色彩方案
- **背景色**：`#0a0a0a` 深色背景（接近黑色）
- **主要玻璃色**：`rgba(255, 255, 255, 0.1)` 半透明白色
- **邊框色**：`rgba(255, 255, 255, 0.2)` 更明顯的邊框
- **高亮色**：
  - 藍色：`#0084FF` / `#00A6FF`
  - 紫色：`#9B3DFF` / `#B366FF`
  - 漸變：藍→紫
- **文字色**：`#ffffff` 白色主文本，`#b0b0b0` 輔助文本

### 2.2 Liquid Glass 設計元素
```css
/* 基礎玻璃效果 */
backdrop-filter: blur(24px);
background: rgba(255, 255, 255, 0.12);
border: 1px solid rgba(255, 255, 255, 0.26);
border-radius: 24px;
box-shadow: 0 28px 70px rgba(0, 0, 0, 0.18);
```
- 背景使用兩個 radial-gradient 光暈：深藍到紫粉，慢慢漂浮並帶輕微視差效果。
- 卡片 hover 時應有柔光浮起效果，畫面更具層次感。
- Timeline 應採用左側垂直軸、圓點與發光效果，提升 Apple 風格質感。

### 2.3 排版
- **標題字體**：系統字體棧（-apple-system, BlinkMacSystemFont, Segoe UI）
- **標題大小**：H1 48px (手機 32px)、H2 32px (手機 24px)、H3 24px (手機 18px)
- **行高**：1.6（段落）、1.4（標題）
- **字距**：適度增加可讀性

### 2.4 間距
- **容器寬度**：Max 1200px、內邊距 40px (手機 20px)
- **區塊間距**：60px (手機 40px)
- **元素間距**：20px-30px

---

## 3. 頁面結構（8 大區塊）

### 3.1 導覽列（固定浮動）
- **位置**：頁面右側垂直浮動，或頂部水平（手機）
- **功能**：8 個快速導覽點，指向各區塊
- **樣式**：Liquid Glass 風格，帶圓點指示符
- **互動**：滾動時自動高亮對應區塊
- **響應式**：
  - 桌面 ≥ 768px：右側豎向排列
  - 手機 < 768px：頂部橫向或隱藏（可展開）

### 3.2 Section 1：Hero（頭像 + 定位）
```
┌─────────────────────────────┐
│     [圓形頭像 200x200]        │
│     王小明                    │
│     AI 工程師                 │
│     "用技術解決現實問題"      │
│                              │
│ [求職方向 Pills]:            │
│ [AI/ML] [Data Science]       │
│ [FinTech] [Startup]          │
└─────────────────────────────┘
```
- **佈局**：垂直居中，flex 居中
- **頭像**：圓形，200x200px，帶微妙投影
- **定位文**：大字體，帶漸變色效果
- **Pills**：帶 border，hover 變高亮色

### 3.3 Section 2：About（關於我）
```
┌─────────────────────────────┐
│ 🎯 About Me                  │
│                              │
│ [3 段自介文本]               │
│                              │
│ 📍 基本資訊卡片              │
│ ┌──────────────────────┐     │
│ │ 位置: 台北市         │     │
│ │ 語言: 中文、英文     │     │
│ │ 求職方向: [Pills]    │     │
│ └──────────────────────┘     │
└─────────────────────────────┘
```
- **布局**：上文下圖
- **文本**：2-3 段，每段 3-4 行
- **卡片**：Liquid Glass，3 列資訊

### 3.4 Section 3：Skills（核心技能）
```
┌─────────────────────────────┐
│ 💡 Skills                    │
│                              │
│ 🔷 Backend (Python / Node)  │
│ [FastAPI] [Django] [Express]│
│ [PostgreSQL] [Redis] ...    │
│                              │
│ 🟢 Frontend (Web/Mobile)     │
│ [React] [Swift] [TypeScript]│
│ [TailwindCSS] ...           │
│                              │
│ 🟣 AI / ML                  │
│ [PyTorch] [TensorFlow]      │
│ [LangChain] ...             │
│                              │
│ 🔷 DevOps & Tools           │
│ [Docker] [Git] [AWS] ...    │
└─────────────────────────────┘
```
- **分類**：4-5 組技能類別
- **每組**：分類標題 + Tag 雲
- **Tag 樣式**：圓角 border，hover 變色
- **顏色**：每組不同的色系

### 3.5 Section 4：Education（學歷）
```
Timeline 樣式
━━━━━━━━━━━━━━━━━━━━━━━━━━
  ●  2020-2024   中原大學資訊管理系
     累計 GPA: 3.8/4.0
     獎學金: 3 次

  ●  2025-Now    進修課程 (AI/ML)
     完成 15+ 線上課程
━━━━━━━━━━━━━━━━━━━━━━━━━━
```
- **布局**：左圓點、右文本
- **時間線**：垂直連線
- **內容**：學校/課程名稱 + 時間 + 描述
- **統計**：數字化成果（GPA、獎項、課程數）

### 3.6 Section 5：Experience（經歷）
```
Timeline 樣式
━━━━━━━━━━━━━━━━━━━━━━━━━━
  ●  2023-2024   實習 @ 科技新創
     Senior ML Engineer
     
     成果:
     • 模型準確度提升 15% ↑
     • 減少推論時間 40% ⚡
     • 帶領 3 名初級工程師
     
  ●  2022-2023   實習 @ FinTech 公司
     Data Analyst
     
     成果:
     • 構建風險評估模型
     • 節省成本 $50K 年度
━━━━━━━━━━━━━━━━━━━━━━━━━━
```
- **布局**：Timeline，圖文混合
- **職位信息**：公司 + 職位 + 時間
- **成果**：3-5 點數字化指標
- **圖標**：簡單 emoji 突顯成果

### 3.7 Section 6：Awards（競賽獎項）
```
Grid 卡片佈局（3 列）
┌─────────┬─────────┬─────────┐
│ 🥇      │ 🏅      │ 🎖️      │
│ 競賽     │ 獎項    │ 獎項    │
│ 2024    │ 2023    │ 2022    │
│ [詳情]  │ [詳情]  │ [詳情]  │
└─────────┴─────────┴─────────┘
```
- **卡片**：Liquid Glass 風格，300x200px
- **內容**：獎項 emoji badge + 名稱 + 日期 + 簡短描述
- **響應**：手機 1 列、平板 2 列、桌面 3 列
- **Hover**：卡片浮起、背景變亮

### 3.8 Section 7：Projects（作品集）
```
Grid 卡片佈局（2 列）
┌──────────────────┬──────────────────┐
│ 卡片 1:          │ 卡片 2:          │
│ [縮圖/Logo]      │ [縮圖/Logo]      │
│ 項目名稱         │ 項目名稱         │
│ 簡述 2-3 行      │ 簡述 2-3 行      │
│ [Live] [GitHub] │ [Live] [GitHub]  │
├──────────────────┼──────────────────┤
│ 卡片 3:          │ 卡片 4:          │
│ ...              │ ...              │
└──────────────────┴──────────────────┘
```
- **卡片**：Liquid Glass，16:9 比例
- **每卡**：圖片/Logo + 標題 + 描述 + 技術標籤 + 按鈕
- **按鈕**：Live Demo / GitHub Repo (可選)
- **響應**：手機 1 列、桌面 2 列

### 3.9 Section 8：Contact（聯絡方式）
```
┌─────────────────────────────┐
│ 📧 Get in Touch             │
│                              │
│ 想聊天？歡迎聯繫！          │
│                              │
│ [Email] [GitHub] [LinkedIn] │
│ [Instagram]                 │
│                              │
│ 或直接掃描下方 QR code      │
│ [QR Code 圖片]              │
└─────────────────────────────┘
```
- **布局**：文字 + 4 個按鈕
- **按鈕**：圓形 60x60px，Liquid Glass 風格
- **按鈕顏色**：各平台特色色（藍、白、藍、粉）
- **Hover**：放大 + 背景變亮

---

## 4. 互動功能

### 4.1 導覽列
- **自動高亮**：根據滾動位置高亮當前區塊
- **平滑滾動**：點擊導覽點平滑滾動到該區塊
- **Sticky**：導覽列保持固定在視窗

### 4.2 視差效果（可選）
- Hero 部分背景稍微視差滾動
- 增加視覺層深感

### 4.3 Lazy Loading（可選）
- 卡片在滾動進入時淡入
- 性能優化

### 4.4 Dark Mode 預設
- 整個網站預設深色主題
- 符合 Apple 現代設計語言

---

## 5. 技術實現

### 5.1 檔案結構
```
my-resume/
├── index.html（唯一檔案）
├── spec.md（本文件）
└── README.md（部署說明）
```

### 5.2 HTML 結構
- 語義化 HTML5（`<header>`, `<section>`, `<footer>`）
- 無障礙考慮（ARIA labels, semantic HTML）
- 完全單檔：CSS 內嵌在 `<style>` 標籤
- Vanilla JS 用於互動（無 jQuery）

### 5.3 CSS 特性
- **CSS Grid / Flexbox**：響應式佈局
- **CSS Variables**：主題色管理
- **Media Queries**：手機 ≥ 768px 斷點
- **Animations**：Smooth transitions（300ms）

### 5.4 JavaScript 功能
- 導覽列滾動偵測
- 平滑滾動到區塊
- 卡片懶加載（Intersection Observer API）
- 無 DOM 庫依賴

---

## 6. 響應式斷點

| 裝置 | 寬度 | 調整 |
|------|------|------|
| 手機 | < 768px | 單列、更大字體、簡化導覽 |
| 平板 | 768px - 1024px | 2 列、調整間距 |
| 桌面 | ≥ 1024px | 完整設計、3 列卡片 |

---

## 7. 假資料示例

### 用戶信息
- **姓名**：王小明
- **職位**：AI 工程師
- **一句話定位**："用深度學習驅動業務決策"
- **求職方向**：AI/ML, FinTech, 顧問業
- **位置**：台北市
- **語言**：中文(母語), 英文(工作流暢)

### Skills 分類
1. **Backend**: Python, FastAPI, Django, Node.js, Express
2. **Frontend**: React, TypeScript, TailwindCSS, Swift
3. **AI/ML**: PyTorch, TensorFlow, LangChain, Hugging Face
4. **DevOps**: Docker, AWS, Git, CI/CD

### Education
- 中原大學資訊管理系（2020-2024）GPA 3.8/4.0
- 獲獎學金 3 次
- Deep Learning Specialization (Coursera)

### Experience
- 2024H1：新創 X 公司 - ML 工程師實習
  - 模型準確度 ↑ 15%
  - 推論時間 ↓ 40%
- 2023H2：FinTech Y 公司 - 資料分析師實習
  - 風險模型構建
  - 成本節省 $50K/年

### Awards
- 2024：AI 競賽亞軍（某大學）
- 2023：Hackathon 最佳社會影響力奬
- 2022：學生論文競賽優選獎

### Projects
1. **AI ChatBot with RAG**
   - 使用 LangChain + OpenAI 構建企業知識庫
   - 技術：Python, FastAPI, PostgreSQL, React

2. **金融風險評估模型**
   - 時間序列預測 + 風險評分
   - 技術：PyTorch, scikit-learn, Plotly

3. **個人履歷作品集網站**
   - 本項目本身！
   - 技術：HTML, CSS, Vanilla JS

---

## 8. 部署說明

### 8.1 GitHub Pages 部署
```bash
# 1. 創建 repo: my-resume
# 2. 將 index.html 推送到 main 分支
# 3. GitHub Settings → Pages → Deploy from main
# 4. 訪問：https://username.github.io/my-resume
```

### 8.2 自訂域名（可選）
- 在 repo 根目錄添加 `CNAME` 檔案
- 內容：yourdomain.com

---

## 9. 開發時程

- [ ] 確認 spec（本文件）
- [ ] 開發 HTML 結構 + 假資料
- [ ] 實現 Liquid Glass CSS 樣式
- [ ] 實現響應式設計
- [ ] 實現導覽列導航功能
- [ ] 實現卡片懶加載動畫
- [ ] 測試各裝置相容性
- [ ] 優化效能（圖片壓縮、首屏加載）
- [ ] 推送 GitHub Pages

---

## 10. 後續替換內容

使用者確認後，僅需替換以下部分：
- 個人資訊（姓名、職位、頭像）
- Skills 技能清單
- Education 學歷記錄
- Experience 經歷描述
- Awards 獲獎清單
- Projects 作品資訊
- Contact 聯絡方式

---

## 檢查清單

- [x] Apple Liquid Glass 設計風格
- [x] 手機與桌面響應式
- [x] 8 大區塊完整
- [x] 浮動 TOC 導覽
- [x] 單一 HTML 檔案（CSS 內嵌）
- [x] 無框架依賴
- [x] GitHub Pages 部署就緒
- [x] 假資料示例完整

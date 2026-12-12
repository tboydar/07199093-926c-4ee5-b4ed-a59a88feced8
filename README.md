# FlowConnect

FlowConnect 是一個採用繁體中文介面的 API 串接與工作流程自動化前端原型。專案使用 React、Vite、TypeScript、Tailwind CSS 與 shadcn-ui，提供工作流程、API 市集、討論區與專案管理等頁面，適合作為產品介面雛型或前端開發起點。

目前畫面中的工作流程、API、討論與專案資料都是前端內建的範例資料；此 repo 尚未包含後端 API、身分驗證或資料持久化機制。

## 介面導覽

本機啟動後，可依下列路徑瀏覽介面。各頁資料直接定義在頁面元件中，完整路由見 [App.tsx](src/App.tsx)。

| 路徑 | 頁面元件 |
| --- | --- |
| `/` | [儀表板](src/pages/Index.tsx) |
| `/workflows` | [工作流程](src/pages/Workflows.tsx) |
| `/apis` | [API 市集](src/pages/Apis.tsx) |
| `/discussions` | [討論區](src/pages/Discussions.tsx) |
| `/projects` | [專案管理](src/pages/Projects.tsx) |

## 用 Stripe 驗證搜尋和分類

開啟 `/apis`，在預設的「精選 API」輸入 `sTrIpE`。先保留搜尋字串，依序切換分頁。

| 操作 | 預期看到的結果 |
| --- | --- |
| 留在「精選 API」 | GitHub、Slack、Google Sheets 三張精選卡仍在 |
| 切到「全部 API」 | 只剩 Stripe API |
| 在「分類瀏覽」選「生產力工具」，再回「全部 API」 | 沒有符合兩個條件的項目 |
| 清空搜尋框，保留分類 | GitHub API 和 Google Sheets API |

[市集頁](src/pages/Apis.tsx)分別計算 `featuredApis` 和 `filteredApis`。後者會先把名稱、說明與查詢字串轉成小寫，因為 [`includes()` 會區分大小寫](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)。分類卡上的 67 是示意數字，驗收時請以這八筆範例資料的篩選結果為準。

## 功能亮點

- **首頁儀表板**：摘要統計、近期工作流程、最新討論與熱門 API。
- **工作流程管理**：工作流程卡片、狀態標籤、觸發次數、節點數量、最後執行時間與搜尋介面。
- **API 市集**：精選 API、完整列表、分類瀏覽、搜尋欄、使用者數、評分與價格標籤。
- **討論區**：討論列表、熱門話題、待解答清單、分類瀏覽、標籤、投票數、瀏覽數與回覆數。
- **專案管理**：專案狀態、優先級、進度條、任務統計、截止日期、團隊成員與星標專案。
- **現代化 UI 基礎**：以 shadcn-ui / Radix UI、Tailwind CSS 與 lucide-react 圖示組成，並包含深色系頁面設計與響應式 grid 版面。

## 技術棧

- Vite 8
- React 18
- TypeScript
- React Router 7
- TanStack Query
- Tailwind CSS
- shadcn-ui / Radix UI
- lucide-react
- ESLint

## 環境需求

- Node.js 22.12 以上（建議採用維護中的 LTS 版本）
- npm

建議使用 [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) 管理 Node.js 版本。

## 安裝與本機執行

```sh
# 複製 repo 並進入專案目錄
git clone https://github.com/tboydar/07199093-926c-4ee5-b4ed-a59a88feced8.git
cd 07199093-926c-4ee5-b4ed-a59a88feced8

# 安裝相依套件（依 package-lock.json 鎖定版本）
npm ci

# 啟動開發伺服器
npm run dev -- --host 127.0.0.1
```

上面的指令將開發伺服器限定在本機。先開啟 <http://127.0.0.1:8080/>。若連接埠已被占用，請以終端機顯示的網址為準。

### 常用指令

| 指令 | 用途 |
| --- | --- |
| `npm run dev` | 啟動 Vite 開發伺服器 |
| `npm run build` | 建立 production 版本到 `dist/` |
| `npm run build:dev` | 以 development mode 建立版本 |
| `npm run preview` | 本機預覽 production build |
| `npm run lint` | 執行 ESLint 檢查 |

目前 `package.json` 尚未定義測試指令。

## 專案結構

```text
.
├── index.html                 # HTML 入口與社群分享 metadata
├── public/                    # favicon、robots.txt 與靜態資產
├── src/
│   ├── main.tsx               # React 應用程式入口
│   ├── App.tsx                # 全域 providers 與路由設定
│   ├── index.css              # Tailwind 與設計系統 CSS variables
│   ├── pages/                 # 首頁、工作流程、API 市集、討論區、專案管理、404
│   ├── components/ui/         # shadcn-ui 元件庫
│   ├── hooks/                 # use-mobile、use-toast hooks
│   └── lib/                   # 共用工具（例如 cn class 合併工具）
├── components.json            # shadcn-ui 設定與路徑 aliases
├── tailwind.config.ts         # Tailwind 主題、色票與動畫設定
├── vite.config.ts             # Vite、dev server 與 `@` alias 設定
└── package.json               # npm scripts 與相依套件
```

## 設定說明

- **不需要環境變數**：目前程式碼沒有讀取 `import.meta.env` 或 `process.env`，也未呼叫外部 API。
- **開發伺服器**：`vite.config.ts` 將 host 設為 `127.0.0.1`、port 設為 `8080`。
- **路徑 alias**：`vite.config.ts` 將 `@` 對應到 `./src`。
- **shadcn-ui**：`components.json` 定義 Tailwind 設定位置、CSS 入口，以及 `@/components`、`@/lib`、`@/hooks` 等 aliases。
- **Tailwind 主題**：`tailwind.config.ts` 使用 CSS variables 管理前景、背景、primary、secondary、sidebar 等設計 token。

## 使用 Lovable 編輯與部署

原始專案由 Lovable 產生，以下操作需要對應專案權限。自行複製的版本可直接使用上面的本機開發流程。

- 開啟 [Lovable Project](https://lovable.dev/projects/07199093-926c-4ee5-b4ed-a59a88feced8) 後，可以直接用 prompt 編輯；透過 Lovable 完成的變更會自動 commit 到此 repo。
- 也可以在本地使用慣用的 IDE 編輯，push 後會反映到 Lovable。
- 部署時可開啟 Lovable 專案並點選 **Share → Publish**。
- 若要連接自訂網域，請到 **Project → Settings → Domains** 點選 **Connect Domain**；詳細步驟見 [Setting up a custom domain](https://docs.lovable.dev/tips-tricks/custom-domain#step-by-step-guide)。

## 常見問題

### 為什麼畫面資料都是固定的？

目前範例資料直接定義在各頁面元件中，例如 `src/pages/Workflows.tsx`、`src/pages/Apis.tsx`、`src/pages/Discussions.tsx` 與 `src/pages/Projects.tsx`。重新整理後不會保存新增或修改內容，因為尚未接後端或瀏覽器儲存機制。

### 為什麼部分按鈕沒有實際操作？

此 repo 目前是前端介面原型。多數「新增」、「編輯」、「刪除」、「開始使用」等按鈕尚未串接實際建立、修改或刪除資料的功能。

### 可以改成其他 port 嗎？

可以。調整 `vite.config.ts` 中 `server.port` 的數值即可；若要允許外部裝置存取，也請一併確認 `server.host` 設定是否符合需求。

### 有自動化測試嗎？

目前沒有測試 script 或測試檔。現階段可用的基本驗證方式是 `npm run lint` 與 `npm run build`。

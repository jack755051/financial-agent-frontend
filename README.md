# Financial Agent Frontend

Financial Agent Frontend 是金融自動化助理系統的前端專案，負責提供台股資料查詢、視覺化與操作介面。此專案預計與後端服務協作，呈現即時行情、歷史資料、快取後的查詢結果與金融資料管理流程。

## 專案定位

本前端專案是 Financial Agent 系統的使用者介面層，後端服務則負責資料擷取、快取與儲存。

後端服務簡述：

> Financial Agent Backend 是以 NestJS 建置的金融自動化助理後端服務，串接 FinMind API 取得台股即時與歷史資料，並整合 Redis 快取機制與 PostgreSQL 資料管理，提供 Taiwan stock market financial data agent 所需的資料存取與服務介面。

前端主要目標：

- 提供台股資料查詢與金融資料操作入口
- 串接後端 API，呈現即時與歷史市場資料
- 支援未來擴充圖表、篩選、觀察清單與自動化分析結果
- 透過 Angular SSR 改善首屏載入與部署彈性

## 技術組成

- Angular 21
- Angular SSR
- TypeScript 5.9
- RxJS
- Express SSR server
- Tailwind CSS 4 / PostCSS
- Vitest
- npm 11

## 專案結構

```text
financial-agent-frontend/
├── public/                 # 靜態資源
├── src/
│   ├── app/                # Angular application root、routes、config
│   ├── main.ts             # Browser bootstrap entry
│   ├── main.server.ts      # Server bootstrap entry
│   ├── server.ts           # SSR Express server entry
│   ├── styles.css          # Global styles
│   └── index.html          # HTML shell
├── angular.json            # Angular workspace configuration
├── package.json            # Scripts and dependencies
├── tsconfig*.json          # TypeScript configuration
└── README.md
```

## 開發環境

建議使用：

- Node.js 20 或更新版本
- npm 11

安裝依賴：

```bash
npm install
```

啟動本地開發伺服器：

```bash
npm start
```

啟動後開啟：

```text
http://localhost:4200/
```

## 常用指令

建立 production build：

```bash
npm run build
```

開發模式持續建置：

```bash
npm run watch
```

執行單元測試：

```bash
npm test
```

執行 SSR build 後的 server：

```bash
npm run serve:ssr:financial-agent-frontend
```

## 分支策略

本專案規劃使用三個主要分支：

- `master`：保留在第一個初始化 commit，作為專案起始點
- `main`：穩定版本分支
- `develop`：日常開發整合分支

一般功能開發建議從 `develop` 建立 feature branch，完成後再合併回 `develop`，並依發布需求同步到 `main`。

# 藥理所群島 · NDMU Pharmacology Orientation

國防醫學大學藥理學研究所 115 學年度新生導覽網站。八座 3D 小島，對應新生要知道的八件事：
迎新、師資研究、課程、選指導教授、專題討論、公共空間、獎學金、畢業要求，外加「兩年航線」時間軸與分機表。

- **內容來源：**《國防醫學大學藥理學研究所研究生學習手冊》115 學年度版。手冊中黃底「待確認／待填」的資訊沒有放上網站。
- **修改文字：** 全部在 `src/data/site.ts`。
- **插圖：** 以 Higgsfield 生成（清單在 `src/data/images.ts`），第一次 `npm run dev` / 部署時自動下載到 `public/images/`。
- **技術：** Vite + React + TypeScript + Tailwind CSS v4（shadcn 專案結構），Three.js 程序化 3D 群島。

## 本機預覽

```bash
npm install
npm run dev
```

## 發佈到 GitHub Pages（網頁操作即可）

1. 在 GitHub 建立新的 **Public** repo（例如 `pharmacology-island`），不要勾 README。
2. 「uploading an existing file」→ 把這個資料夾**裡面的所有檔案**拖進去 → Commit。
3. 確認 `.github/workflows/deploy.yml` 有上傳；沒有的話用 Add file → Create new file 建立。
4. Settings → Pages → Source 選 **GitHub Actions**。
5. 等 Actions 出現綠色勾勾，網址為 `https://<帳號>.github.io/<repo 名稱>/`。

## 嵌入學校網站

學校系統會過濾 github.io 的 iframe，但允許 script.google.com。可用 Google Apps Script 包一層（`doGet` 回傳一個全版 iframe，
`setXFrameOptionsMode(ALLOWALL)`），再把 Apps Script 的 `/exec` 網址嵌入學校頁面。

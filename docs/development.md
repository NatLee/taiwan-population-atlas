[回到 README](../README.md)

# 開發

## 快速上手

需要 Node.js 22.12 以上（CI 用 Node 24）。

```bash
git clone https://github.com/NatLee/taiwan-population-atlas.git
cd taiwan-population-atlas
npm ci
npm run dev        # 開發伺服器，預設 http://localhost:5173/
```

其他指令：

| 指令 | 做什麼 |
|---|---|
| `npm test` | 跑 Vitest 測試（資料轉換、縣市對照、元件、整個 App） |
| `npm run lint`、`npm run typecheck` | ESLint 和 TypeScript 檢查 |
| `npm run build` | 打包到 `dist/`；設定 `BASE_PATH=/repo-name` 可以部署到子路徑 |
| `npm run data:build` | 用 `data/` 裡的輸入重新產生 `public/data/` |
| `npm run data:update` | 先下載最新資料（`data:fetch`），再重新產生（`data:build`） |
| `npm run cover` | 用最新資料重畫 `docs/images/cover.html`，再用瀏覽器存成 PNG |

## 專案結構

```text
src/
  domain/       縣市對照表、指標、時間、資料來源（網頁和資料腳本共用）
  lib/          配色、色階、格式化、網址狀態
  components/   地圖、時間軸、指標選單、資訊分頁、趨勢圖
  hooks/        載入資料、主題、音效、播放
scripts/data/   data:fetch 和 data:build，以及轉換用的解析器
data/           轉換的輸入：legacy-2017/ 和 sources/
public/data/    data:build 的輸出，網頁直接讀
docs/images/    封面和截圖
```

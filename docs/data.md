[回到 README](../README.md)

# 資料

## 來源與授權

| 資料 | 提供者 | 時間範圍 | 授權 |
|---|---|---|---|
| [人口增加─按區域別分](https://data.gov.tw/dataset/14223) | 內政部 | 1997-01 起，按月 | [政府資料開放授權條款－第 1 版](https://data.gov.tw/license) |
| 家庭收支調查：[可支配所得](https://data.gov.tw/dataset/9415)、[儲蓄](https://data.gov.tw/dataset/9416)、[所得總額](https://data.gov.tw/dataset/9417)、[所得收入總計](https://data.gov.tw/dataset/9418)、[消費支出](https://data.gov.tw/dataset/9420)（平均每戶，按區域別分） | 行政院主計總處 | 1998 起，按年 | 政府資料開放授權條款－第 1 版 |
| [直轄市、縣市界線](https://data.gov.tw/dataset/7442)，經 [taiwan-atlas](https://github.com/dkaoster/taiwan-atlas) 轉成 TopoJSON | 內政部國土測繪中心 | 現行 22 縣市 | 政府資料開放授權條款－第 1 版（taiwan-atlas 本身為 MIT） |
| 維基百科「YYYY年臺灣」條目的大事記 | 維基百科貢獻者 | 1997 起 | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant) |

家庭收支調查不含金門縣和連江縣，所以這兩縣在所得類指標顯示為「尚無資料」。新聞文字取自維基百科，`public/data/events.json` 和 `data/sources/wikipedia/` 依 CC BY-SA 4.0 授權，不屬於下面的 Apache-2.0。

## 資料流程

```mermaid
flowchart LR
  subgraph inputs["輸入（data/）"]
    legacy["legacy-2017/<br/>2017 黑客松的 JSON"]
    sources["sources/<br/>最新 CSV、維基百科原始碼、manifest.json"]
  end
  gov["data.gov.tw API<br/>內政部、主計總處"] -->|npm run data:fetch| sources
  wiki["維基百科 API<br/>YYYY年臺灣"] -->|npm run data:fetch| sources
  atlas["taiwan-atlas<br/>縣市界線"] --> build
  legacy --> build
  sources --> build["npm run data:build<br/>對照縣市代碼<br/>新資料覆蓋舊資料並比對差異<br/>新聞標上縣市"]
  build --> out["public/data/<br/>atlas.json、events.json、counties.topo.json"]
  out --> app["瀏覽器<br/>地圖、時間軸、趨勢圖、新聞"]
```

- **兩層輸入**：先讀 2017 年的 JSON，再用 `data:fetch` 下載的最新表格覆蓋。新資料缺的格子不會蓋掉舊值。每次建置都會比對兩者重疊的部分：2026-11-04 這次，人口資料 20,082 個數字有 5 個不同（都是小數第二位差 0.01，屬於來源修正），家庭收支 1,890 個數字完全相同。這也確認了 2017 年 JSON 的轉換是對的。
- **下載網址不寫死**：`data:fetch` 每次都先查 data.gov.tw 的資料集說明，再找下載連結。內政部的 CSV 只有 2020 年的片段，所以改用資料集說明裡的統計查詢網址，把結束年月設成本月。
- **可以重現**：`public/data/` 不含時間戳記，同樣的輸入一定產生同樣的檔案。CI 會重跑 `data:build`，輸出和 commit 的不同就失敗。
- **「-」代表 0**：政府統計表用「-」表示數值為零。資料本身可以驗證：2026-11 下載的表格裡，自然增加率是「-」的 40 個月中，有 39 個月的總增加率剛好等於社會增加率。空白格則是「不知道」，畫面顯示「尚無資料」。

## 縣市改制怎麼處理

2010-12-25 臺北縣升格為新北市，臺中、臺南、高雄的縣和市各自合併升格；2014-12-25 桃園縣升格為桃園市。

- **統計數字**：內政部和主計總處都已經把歷年數字依現行 22 縣市回溯計算。例如 1997 年的「新北市」就是當時的臺北縣，「臺中市」是臺中縣加臺中市。所以 1997 年到現在可以直接比較，不用自己拆併。畫面上選到這些縣市時會註明改制日期。
- **名稱對照**：`src/domain/counties.ts` 記下每個縣市的代碼、舊名稱和改制日期，也把「台」統一成「臺」。所有輸入都先經過這張表；遇到表上沒有的名稱，建置會直接失敗，不會默默丟掉。
- **新聞**：新聞提到舊名稱（例如「臺北縣」）會歸到現在的縣市（新北市）。「臺北」「新竹」「嘉義」這類同時指兩個縣市的簡稱不會猜，但如果維基百科原文連結到「臺北市」，就會算臺北市。

## 更新資料

```bash
npm run data:update   # 下載最新資料並重新產生 public/data/
npm test              # 確認轉換和畫面都還正常
```

`data/sources/manifest.json` 會記下每個檔案的網址、下載時間和 SHA-256，維基百科則記下條目的版本號，任何人都可以回頭對照。

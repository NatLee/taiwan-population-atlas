> [!NOTE]
> 這是 **2017 年嘉義黑客松**（Chiayi Hackathon）的作品「人口變遷視覺分析工具」，**2026 年用 React、TypeScript 和 D3 重寫**。
> 原本的 jQuery 版本留在 git 歷史裡（commit `15ea329`），想看當年的樣子可以 checkout 回去。

# 人口變遷視覺分析工具 · Taiwan Population Atlas

![人口變遷視覺分析工具：1997 年到 2026 年各縣市人口增減的地圖](docs/images/cover.png)

[![CI](https://github.com/NatLee/taiwan-population-atlas/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/taiwan-population-atlas/actions/workflows/ci.yml)
[![Deploy](https://github.com/NatLee/taiwan-population-atlas/actions/workflows/pages.yml/badge.svg)](https://github.com/NatLee/taiwan-population-atlas/actions/workflows/pages.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Data: 政府資料開放授權條款](https://img.shields.io/badge/data-政府資料開放授權條款-green.svg)](https://data.gov.tw/license)

在地圖上看臺灣 22 個縣市的人口怎麼變：哪裡在長、哪裡在縮，是因為出生死亡還是搬來搬去，再對照各地的家庭所得和儲蓄。拉時間軸或按播放，30 年的變化會在地圖上動起來；點一個縣市可以看它的歷年走勢和當月新聞，也可以拉幾個縣市放在一起比較。資料來自政府開放資料平台和維基百科，附有可以重跑的轉換腳本。

**線上版**：<https://natlee.github.io/taiwan-population-atlas/>

## 功能

- **九種指標**：人口數、各種增加率，以及家庭的所得、儲蓄和支出。
- **時間軸會動**：1997 年起的人口資料按月、所得資料按年，按播放就看得到變化。
- **點縣市看細節**：排名、比去年同期、歷年走勢，還有當月新聞。
- **比較縣市**：最多 4 個縣市畫在同一張圖。
- **網址就能分享**，例如 [2008 年 5 月新北市的社會增加率](https://natlee.github.io/taiwan-population-atlas/?metric=socialIncreaseRate&period=2008-05&county=65000)。
- 配色考慮色盲，支援深色模式、手機和鍵盤操作。

## 畫面

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-desktop.png" alt="淺色模式：2008 年 5 月的社會增加率，選取新北市並比較桃園市和嘉義縣" width="100%">
      <br><b>社會增加率</b><br>選取新北市，並比較桃園市和嘉義縣
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/screenshot-dark.png" alt="深色模式：2025 年的可支配所得，選取新竹市並比較臺北市和南投縣" width="100%">
      <br><b>可支配所得</b><br>選取新竹市，並比較臺北市和南投縣
    </td>
  </tr>
</table>

## 快速上手

直接打開[線上版](https://natlee.github.io/taiwan-population-atlas/)。要在本機跑，需要 Node.js 22.12 以上：

```bash
git clone https://github.com/NatLee/taiwan-population-atlas.git
cd taiwan-population-atlas
npm ci
npm run dev        # 開發伺服器，預設 http://localhost:5173/
```

## 文件

| 文件 | 內容 |
|---|---|
| [功能與畫面](docs/features.md) | 每個功能的細節、手機版，以及 2017 年版本的樣子 |
| [資料](docs/data.md) | 來源與授權、處理流程、縣市改制怎麼處理、怎麼更新 |
| [開發](docs/development.md) | 所有指令、專案結構 |

## 授權

程式碼以 [Apache-2.0](LICENSE) 授權。資料各自依來源的授權：政府開放資料為政府資料開放授權條款－第 1 版，維基百科的新聞文字為 CC BY-SA 4.0。

## English summary

Taiwan Population Atlas maps population change and household income for Taiwan's 22 counties and cities: monthly population and growth rates since 1997 (Ministry of the Interior) and yearly household-survey figures since 1998 (DGBAS), with the events of each month from Chinese Wikipedia. You can play through time, open a county's trend, compare up to four counties, switch to dark mode and share any view by URL. It started as a 2017 Chiayi hackathon project and was rewritten in 2026 with Vite, React, TypeScript, Tailwind CSS and D3. `npm run data:update` downloads the latest tables and rebuilds the data files reproducibly. Code: Apache-2.0; data: Taiwan Open Government Data License v1 and CC BY-SA 4.0 (Wikipedia text).

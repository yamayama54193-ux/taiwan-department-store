# 台灣百貨 Taiwan Department Store

一間線上的台灣品牌百貨。照「食衣住行育樂」分成地上 17 層、地下 4 層，一層一層逛台灣人自己做、自己設計的品牌。

**網站：** https://yamayama54193-ux.github.io/taiwan-department-store/

## 這是什麼

這是一個無聊的願望專案：只是想記錄有哪些台灣品牌，把 Google 試算表裡的筆記，用 AI（Claude Opus 5.5，2026）美化成網頁。

- 品牌資料放在 Google 試算表，網站每次打開都會讀最新的內容。
- 每個品牌是一張小卡，可以直接前往官網、粉絲專頁、門市地圖或電話訂購。
- 任何人都可以透過表單推薦品牌，審核後上架。
- 「隔壁的店」收錄和這間百貨做類似事情的店。

本站與所列品牌無合作關係，商品與資訊以各品牌官網為準。

## 樓層

| 大類 | 樓層 |
| --- | --- |
| 樂 | 17F 玩具 |
| 育 | 16F 書店、15F 文具 |
| 行 | 14F 運動戶外 |
| 住 | 13F 傢俱、12F 家電・電子產品、11F 寢具、10F 廚具餐具、9F 生活雜貨 |
| 衣 | 8F 童裝、7F 服飾、6F 鞋、5F 包、4F 飾品配件、3F 保養・香氛・個人清潔、2F 化妝品 |
| 食 | 1F 糕餅甜點、B1 餐廳、B2 飲料、B3 冷凍食品、B4 調味料・乾貨・醬料 |

## 運作方式

```
Google 表單（推薦品牌）
   ↓
投稿試算表（不公開，含聯絡方式）── 人工審核、填樓層、打勾
   ↓  QUERY + IMPORTRANGE，只抓公開欄位
品牌試算表（發布為 CSV）
   ↓  網頁用 fetch 讀取
GitHub Pages 靜態網站
```

- 不需要後端或資料庫，改試算表就等於改網站（Google 發布的 CSV 約有幾分鐘快取）。
- 投稿者的信箱等個資只留在不公開的試算表，不會出現在網站上。


## 資料來源

網站的內容都來自這兩份公開的 Google 試算表，可以直接下載成 CSV：

- [品牌清單（CSV）](https://docs.google.com/spreadsheets/d/e/2PACX-1vR6yYV-n8aCfOBJw2la7ngJwL_svlHFnMZmHLftak0-l8QdTyobfU6FYBwpCX6Ew7M2A43WgKpB5BUp/pub?gid=982976616&single=true&output=csv)
- [隔壁的店（CSV）](https://docs.google.com/spreadsheets/d/e/2PACX-1vR6yYV-n8aCfOBJw2la7ngJwL_svlHFnMZmHLftak0-l8QdTyobfU6FYBwpCX6Ew7M2A43WgKpB5BUp/pub?gid=387901572&single=true&output=csv)


## 檔案

| 檔案 | 內容 |
| --- | --- |
| `index.html` | 百貨首頁：招牌、電梯面板、各樓層品牌小卡 |
| `neighbors.html` | 隔壁的店 |

## 想拿去用

歡迎任何人改良、延伸或拿去利用。

1. Fork 這個專案。
2. 準備你自己的 Google 試算表，欄位為：`樓層`、`品牌名稱`、`簡短介紹`、`官網連結`、`訂購電話`、`Google 地圖連結`。
3. 「檔案 → 共用 → 發布到網路」，選該工作表、格式選 CSV。
4. 把 `index.html` 裡的 `CSV_URL` 換成你的連結（`neighbors.html` 同理）。
5. 開啟 GitHub Pages。



## 推薦品牌與聯絡

- 推薦品牌：網站電梯面板裡的「推薦品牌」，或直接填 [百貨推薦表單](https://docs.google.com/forms/d/e/1FAIpQLSfd5Bj08hKbVndYMaDfzhNSwf2gZDTI3BsjFsf3cg1k1TtX2g/viewform)
- 有任何想法想一起討論，都歡迎到 [Threads](https://www.threads.com/@chillchillchilltrash) 私訊聯繫。

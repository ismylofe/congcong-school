# 🇹🇼 聰聰學堂‧台灣國小版

> 一個免費、開源的國小學習網站，題目全部原創，介面使用繁體中文與台灣用語。

本專案 fork 自 [wuwangzhang1216/ChinaTextbookStudyFree](https://github.com/wuwangzhang1216/ChinaTextbookStudyFree)，把原本的大陸版小學學習平台改成配合台灣國小教材的版本。

---

## 📚 教材範圍

| 科目 | 版本 | 年級 | 狀態 |
|---|---|---|---|
| 數學 | 康軒版 | 三年級上學期 | ✅ 已上架（第 1～9 單元） |
| 國語 | 翰林版 | 三年級上學期 | 🛠️ 製作中 |

康軒版數學三上的單元：10000 以內的數、四位數的加減、毫米、乘法、角、面積、除法、公升和毫升、分數。

## ✨ 功能

- **單元練習**：每個知識點都有重點整理和練習題，難度分成簡單、普通、困難、進階四級。
- **即時回饋**：目前題目都是選擇題，答題後立即顯示對錯並附解析。
- **學習紀錄**：進度存在目前使用的瀏覽器裡，不需要註冊帳號。

### 規劃中

- 測驗模式：自選科目、總題數和各難度題數。
- 每日打卡積分。
- 家長模式：用 PIN 進入，可以扣分並留下紀錄。
- 家長報表。
- 進度搬家：把學習紀錄搬到另一台裝置。

> 家長 PIN 和積分只存在瀏覽器的 localStorage，方便家長管理，不是安全機制，無法防止有人修改資料。

## 🚀 在自己的電腦上執行

需要 Node.js 20 以上、Python 3.9 以上，以及含 `libmp3lame` 的 FFmpeg（請把 Python 和 FFmpeg 加進系統 PATH）。

```bash
git clone https://github.com/ismylofe/congcong-school.git
cd congcong-school
npm ci
npm run dev
```

開啟 [http://localhost:3000](http://localhost:3000)。

只想檢查教材資料和程式型別時：

```bash
cd apps/web
npx tsx scripts/build-data.ts
npm run type-check
```

建置輸出裡會出現「三年級上冊（康軒版）」。

## 📝 新增教材

- 大綱放在 `output/<科目>/outlines/`，題目放在 `output/<科目>/quizzes/`。
- 題目檔名是「大綱檔名（不含 `.json`）+ `_unit<N>.json`」，例如 `康軒版數學三年級上冊_unit1.json`。
- 帶 `edition` 欄位的教材，每個知識點都必須有題目和 `knowledge_summary`，否則建置會失敗。
- 是非題的答案寫「對」或「錯」。

## 📖 題目與教材版權

1. 本站題目與知識整理都是原創，沒有複製課本、習作或其他網站的內容。
2. 單元名稱只用來對應教材進度；康軒、翰林教材的著作權屬於各出版社。
3. 本專案的 MIT 程式授權，不代表取得任何教材內容的使用權。
4. 如果權利人認為內容有問題，請開 Issue 告訴我們，我們會盡快處理。

## 📜 授權

本專案沿用原專案的 **MIT License**，詳見 [LICENSE](LICENSE)。

Copyright (c) 2026 wangzhang wu

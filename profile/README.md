# Cofacts 真的假的

把可疑訊息傳給 LINE 機器人，就能看到志工寫的查核回應。程式、資料、會議記錄全部公開，歡迎一起做。
*Forward a suspicious message to our LINE bot and get fact-checks written by volunteers. Code, data and meeting notes are all open.*

[網站 Website](https://cofacts.tw) ・ [LINE 機器人 LINE bot](https://line.me/R/ti/p/@cofacts) ・ [Cofacts.ai](https://cofacts.ai) ・ hi@cofacts.tw

## 我想幫忙 Get involved

| 我想… I want to… | 從這裡開始 Start here |
|---|---|
| 查核訊息 Fact-check | 到[網站](https://cofacts.tw)挑一則訊息寫回應，或參加約兩個月一次的[查核小聚](https://cofacts.kktix.cc) |
| 寫程式 Code | 看下面的[專案一覽](#專案一覽-projects)和[第一次貢獻](#第一次貢獻程式-your-first-pull-request) |
| 用資料做研究 Use the data | [Hugging Face 開放資料集](https://huggingface.co/datasets/Cofacts/line-msg-fact-check-tw)，每週更新 |
| 找人討論 Talk to us | [g0v Slack](https://join.g0v.tw) 的 `#cofacts` 頻道 |

## 專案一覽 Projects

**使用者看得到的 What people use**

| 專案 | 在做什麼 | 技術 |
|---|---|---|
| [rumors-site](https://github.com/cofacts/rumors-site) | Cofacts 網站：瀏覽可疑訊息、撰寫和評價查核回應<br>*The website* | Next.js |
| [rumors-line-bot](https://github.com/cofacts/rumors-line-bot) | LINE 機器人：收到轉傳的訊息，回覆相符的查核回應<br>*The LINE bot* | Node.js, Svelte |
| [ai](https://github.com/cofacts/ai) | Cofacts.ai：陪志工查資料、草擬回應的 AI 助理，也是開發中的新版網站<br>*AI assistant for fact-checkers, and the next website* | React, Python |

**背後的服務 Behind the scenes**

| 專案 | 在做什麼 | 技術 |
|---|---|---|
| [rumors-api](https://github.com/cofacts/rumors-api) | 儲存和搜尋訊息與回應，網站和機器人都靠它<br>*GraphQL API behind everything above* | Node.js, Elasticsearch |
| [rumors-db](https://github.com/cofacts/rumors-db) | 資料庫的結構定義與遷移程式<br>*Database schema and migrations* | Elasticsearch |
| [url-resolver](https://github.com/cofacts/url-resolver) | 打開訊息裡的網址，抓出標題和摘要<br>*Turns a URL into a title and summary* | Node.js, Puppeteer |
| [media-manager](https://github.com/cofacts/media-manager) | 儲存圖片與檔案，並找出相似的圖片<br>*Stores media and finds similar images* | TypeScript |
| [collab-server](https://github.com/cofacts/collab-server) | 讓多人同時編輯同一份逐字稿<br>*Real-time transcript editing* | TypeScript |
| [rumors-deploy](https://github.com/cofacts/rumors-deploy) | 用 Docker Compose 跑起整套服務的範本，也能看出各服務怎麼連在一起<br>*Compose template and architecture overview* | Docker |

**資料、文件與社群 Data, docs and community**

| 專案 | 在做什麼 |
|---|---|
| [kb](https://github.com/cofacts/kb) | 知識庫：2017 年至今的會議記錄與設計文件<br>*Meeting notes and design docs* |
| [opendata](https://github.com/cofacts/opendata) | 每週把資料庫匯出成開放資料<br>*Weekly open data export* |
| [takedowns](https://github.com/cofacts/takedowns) | 公開記錄下架的內容和封鎖的帳號<br>*Public record of takedowns* |
| [community-builder](https://github.com/cofacts/community-builder) | 社群經營工具：統計、待查核清單、感謝名單<br>*Tools for community organisers* |

<details>
<summary>實驗與已停止開發的專案 Experiments and projects no longer developed</summary>

- 實驗 Experiments：[beta-ai](https://github.com/cofacts/beta-ai)、[worker](https://github.com/cofacts/worker)、[dashboard](https://github.com/cofacts/dashboard)
- 舊的訊息分類模型與資料 Old message classifiers and their data：[rumors-ai](https://github.com/cofacts/rumors-ai)、[rumors-ai-bert](https://github.com/cofacts/rumors-ai-bert)、[rumors-ai-bow](https://github.com/cofacts/rumors-ai-bow)、[rumors-ai-template](https://github.com/cofacts/rumors-ai-template)、[ground-truth](https://github.com/cofacts/ground-truth)
- 舊工具與素材 Old tools and assets：[rumors-fb-bot](https://github.com/cofacts/rumors-fb-bot)、[rumors-crawlers](https://github.com/cofacts/rumors-crawlers)、[rumors-line-bot-log-parser](https://github.com/cofacts/rumors-line-bot-log-parser)、[need-to-check-list-generator](https://github.com/cofacts/need-to-check-list-generator)、[hackmd-sync](https://github.com/cofacts/hackmd-sync)、[mongodb-gsutil](https://github.com/cofacts/mongodb-gsutil)、[puppeteer](https://github.com/cofacts/puppeteer)、[design](https://github.com/cofacts/design)、[grants-landing-template](https://github.com/cofacts/grants-landing-template)
- 他人專案的 fork Forks：[heroku-buildpack-tesseract](https://github.com/cofacts/heroku-buildpack-tesseract)、[next-apollo](https://github.com/cofacts/next-apollo)

</details>

## 第一次貢獻程式 Your first pull request

1. **從 [rumors-site](https://github.com/cofacts/rumors-site#development) 開始最容易。** 只需要 Node.js 24：把 `.env.sample` 複製成 `.env`，執行 `npm install` 和 `npm run dev`，再打開 http://localhost:3000 。範例設定已接到測試用的 API，不用架資料庫，也不用申請金鑰。
2. **找一件事做。** 看 [rumors-site](https://github.com/cofacts/rumors-site/labels/good%20first%20issue) 或 [rumors-line-bot](https://github.com/cofacts/rumors-line-bot/labels/good%20first%20issue) 的 `good first issue`。有些 issue 放了好幾年，動手前請先留言確認還需不需要。
3. **開 PR。** 說明改了什麼、怎麼測試。

想知道大家最近在忙什麼，可以看[每週會議記錄](https://github.com/cofacts/kb/tree/main/src/meetings)。發現資安漏洞請不要開公開 issue，照[資安政策](https://github.com/cofacts/.github/blob/main/SECURITY.md)私下回報。

*Start with rumors-site: it only needs Node.js 24 and already points to a test API. Copy `.env.sample` to `.env`, then run `npm install` and `npm run dev`. Pick a `good first issue`, ask in the issue whether it is still wanted, then open a pull request. Report security problems [privately](https://github.com/cofacts/.github/blob/main/SECURITY.md).*

---

Cofacts 於 2016 年從 [g0v 零時政府](https://g0v.tw)社群開始。*Started in the g0v civic tech community in 2016.*

# 捷伴：一路有聲，出站無礙

![捷伴：說要去哪、電梯動線圖、輔助選單](docs/images/hero.png)

【2026 臺北秋季程式設計節－城市通微服務大黑客松】佳作｜隊伍：得獎的是!?
題目：01「用不了」（數位平權 × 友善共融）

隊伍成員（GitHub）：[@OG-Matcha](https://github.com/OG-Matcha)、[@Applause0219](https://github.com/Applause0219)、[@KevensDreamLand](https://github.com/KevensDreamLand)、[@YUEYUE14](https://github.com/YUEYUE14)、[@hsyisshy](https://github.com/hsyisshy)

## 一、一般參賽者必填項目

### 1. 專案簡介 / Project Overview

**專案目的與想解決的問題**

長輩、視障者、輪椅族在城市通（台北通）App 常卡在三個地方：
- **找不到服務**：服務名稱是公務用語，市民不知道「路燈壞了」要找哪個服務。
- **看不清、按不準**：每個微服務各自設計，字太小、按鈕太小，也沒有單手模式。
- **出門不知道路怎麼走**：搭捷運不知道哪個出口有電梯，電梯排定保養也查不到，到了現場才發現走不了。

我們在城市通 App 上加了三項功能，讓這些族群「用得了」。AI 全部在手機上執行，飛航模式也能用。

**核心功能摘要**

- **找服務**：說一句話（例如「路燈壞了」「家裡水管爆了」）就找到對的市政服務。
- **輔助使用**：每個微服務都有浮動鈕，可以放大字級、開高對比、切換左右手，微服務不用改程式。
- **捷伴**：說要去哪，就規劃能走的捷運無障礙路線；用開放資料避開排定保養的電梯，給唯一建議出口與電梯動線圖，路上用語音一步一步陪到出站。

**Demo Screenshot / GIF**

| 捷伴首頁 | 路線結果 | 電梯動線圖 |
|---|---|---|
| <img src="docs/screenshots/01-jieban-home.png" width="240" alt="捷伴首頁：去一個地方、走常走的路"> | <img src="docs/screenshots/02-jieban-result.png" width="240" alt="路線結果：今天這趟可以走"> | <img src="docs/screenshots/03-jieban-elevator-diagram.png" width="240" alt="進站電梯動線示意圖，由上往下"> |

| 輔助層：浮動鈕 | 輔助層：特大字級選單 | 找服務：說「路燈壞了」 |
|---|---|---|
| <img src="docs/screenshots/04-a11y-normal.png" width="240" alt="微服務頁面右下角的輔助浮動鈕"> | <img src="docs/screenshots/05-a11y-xlarge-menu.png" width="240" alt="輔助選單：念這頁、用講的、字級與對比、換到左手"> | <img src="docs/screenshots/06-find-service-browser.png" width="240" alt="找服務搜尋路燈壞了，結果為有話要說"> |

截圖為桌面 Chrome 以手機尺寸（390×844）拍攝的瀏覽器預覽。輔助層畫面用的是專案內的測試用模擬頁 `tool/a11y/demo/service.html`（臨櫃預約，模擬資料）。瀏覽器版的找服務只用關鍵字規則；在 App 內會再加上裝置端語意模型。

### 2. 系統架構 / System Architecture

![捷伴系統架構：開放資料在建置時打包進 App；輔助層注入微服務網頁；網頁透過自訂 handler 使用手機上的語意模型與系統語音](docs/images/architecture.png)

圖的原始檔：`docs/images/architecture.html`（瀏覽器開啟即可修改）。選用的「分享行程」後端（Cloudflare Workers + KV）不在圖中。

**主要技術堆疊（Tech Stack）**

| 類別 | 使用技術／版本 | 備註 |
|---|---|---|
| App | Flutter 3.47.6（FVM）、`flutter_inappwebview` | 以臺北市政府 [TownPass](https://github.com/taipei-doit/TownPass) 為基礎修改；Android 與 iOS 共用同一份程式。Android `minSdk` 30、arm64 |
| 前端框架 | Vue 3.5 + TypeScript + Vite、Tailwind CSS 4 | 捷伴微服務，原始碼在 `microservices/jieban/`，建置後打包進 App 的 `assets/web/mrt/` |
| 地圖 | MapLibre GL 6 + 國土測繪中心 EMAP 圖磚 | 開源地圖，不用 Google Maps；常用範圍的圖磚預先快取，斷網可看 |
| 裝置端 AI | EmbeddingGemma 2 Text 270M（int4）＋ LiteRT-LM（`flutter_edge_ai` 2.5.5） | 語意搜尋，詳見「二、AI 使用聲明」 |
| 語音 | `speech_to_text` 7.5.0（`onDevice: true`）、`flutter_tts` 4.2.5 | 呼叫手機系統的離線辨識與朗讀，不連雲端 |
| 後端 | Cloudflare Workers + KV（免費方案） | **選用**，只用在「分享行程給家人」；其他功能都不需要後端 |
| 資料庫 | 無 | 開放資料在建置時轉成 JSON 打包；使用者設定存在手機（SharedPreferences） |
| 外部資料 | 臺北市資料大平臺、政府資料開放平臺、Wikidata、OpenStreetMap | 建置時抓取，執行時不連外；清單見「4. 功能說明」 |

### 3. 安裝與執行方式 / Installation & Run

**必要環境**

- Flutter 3.47.6（建議用 [FVM](https://fvm.app/)，版本寫在 `.fvmrc`）
- Node.js v22.6 或以上（檢查腳本用到 `--experimental-strip-types`）
- Android：Android SDK（Android 11 以上、arm64 實機或模擬器）
- iOS：macOS＋Xcode，建議用 iPhone 實機（語音辨識與裝置端模型在模擬器上不一定能用）
- bash（下載模型的腳本用；Windows 可用 Git Bash）

**步驟**

```bash
# 1. 複製專案
git clone https://github.com/taipei-doit/townpass2026-jieban.git
cd townpass2026-jieban

# 2. 下載裝置端模型（約 157 MB，固定修訂版並驗證 SHA-256，放到 assets/models/）
bash tool/semantic_search/fetch_model.sh

# 3. 安裝 App 套件並產生程式碼
fvm flutter pub get
fvm dart run build_runner build --delete-conflicting-outputs

# 4.（選用）重新建置捷伴網頁並打包進 App；repo 裡的 assets/web/mrt/ 已是建好的版本
cd microservices/jieban
npm ci
npm run fetch:data            # 從 data.taipei 重抓最新資料（例如電梯保養排程）
npm run build
node scripts/sync-app.mjs ../..
cd ../..

# 5. 執行（Android 或 iOS 裝置都用同一個指令；iOS 第一次執行前先在 ios/ 跑 pod install）
fvm flutter run
```

只想在電腦瀏覽器看捷伴網頁：

```bash
cd microservices/jieban
npm ci
npm run dev                   # http://localhost:5173/
```

**環境參數（.env）**

App 不需要任何環境變數或金鑰。捷伴網頁只有正式建置時用到 `microservices/jieban/.env.production`，內容是公開網址，不是秘密：

```bash
VITE_TRIP_API=<分享行程後端網址；不設定時改用本機模式>
VITE_PUBLIC_URL=<網頁正式網址，用來產生家人連結>
```

**Docker**：無。App 用 Flutter 建置；網頁是靜態檔案，可以打包進 App，也可以放在任何免費主機。

### 4. 功能說明 / Features

| 功能編號 | 功能名稱 | 簡述 | 資料來源描述 |
|---|---|---|---|
| 4.1 | 找服務 | 首頁浮動鈕或微服務輔助選單進入；用說的或打字描述需求，手機上的語意模型和關鍵字規則一起排序，找出對的市政服務；沒有對應的服務時建議撥 1999 | 無政府資料；服務清單來自城市通 App，「市民會怎麼說」的例句由團隊整理（`tool/semantic_search/phrases.json`） |
| 4.2 | 輔助使用 | App 開任何微服務時自動注入輔助層：字級三段、高對比、左右手、可拖曳的浮動鈕、第一頁按返回直接關閉服務；設定存在 App，換服務也記得 | 無，為內部功能 |
| 4.3 | 捷伴：無障礙路線 | 說要去哪（車站或地點名稱，可說縮寫，例如「北車」「榮總」），規劃有電梯的捷運路線，避開出發日排定保養的電梯，給唯一建議出口 | 臺北市資料大平臺：捷運出入口無障礙電梯與坡道座標、車站無障礙設施、電梯維修預排時程表、無障礙設施異常公告、站間行駛時間、轉乘步行時間（JSON／CSV，建置時抓取） |
| 4.4 | 捷伴：電梯動線圖與語音陪伴 | 進站、出站都畫成由上往下的電梯動線示意圖；路上語音一步一步提醒，電梯壞了一鍵換路線 | 同 4.3（車站無障礙設施的電梯動線欄位） |
| 4.5 | 捷伴：目的地與最後一段路 | 直接說醫院、圖書館、運動中心等地點；出站後提示無障礙斜坡道、人行道與當日施工 | 臺北市資料大平臺：公私立醫院、聯合醫院門診、公園、市圖分館、運動中心、機關學校聯絡資訊、就業服務處、無障礙斜坡道、人行道範圍、今日施工、公園無障礙出入口；內政部地名資料（data.gov.tw）；Wikidata（CC0）與 OpenStreetMap（ODbL）的地名別名 |
| 4.6 | 捷伴：分享行程給家人（選用） | 產生只能看、不能改的家人連結，顯示到了哪一站；不存定位，6 小時後自動刪除 | 無，使用者自己產生的行程狀態 |

<details>
<summary>用到的 21 筆開放資料（名稱與連結）</summary>

**核心資料（臺北市資料大平臺，建置時抓好打包進 App，斷網可用）**

| # | 資料名稱 | 連結 | 在捷伴裡做什麼 |
|---|---|---|---|
| 1 | 臺北捷運車站出入口無障礙電梯、無障礙坡道GPS座標 | https://data.taipei/dataset/detail?id=0a3bb422-9eb5-459b-a9d4-138456516183 | 每站有電梯／坡道的出口與位置；選最靠近目的地的出口 |
| 2 | 臺北捷運車站無障礙設施資料 | https://data.taipei/dataset/detail?id=3c799405-4e44-40dd-b747-daed09e88cdb | 電梯動線（畫成示意圖）、輪椅停靠車廂、開門側、無障礙閘門、廁所 |
| 3 | 臺北捷運車站電梯維修預排時程表 | https://data.taipei/dataset/detail?id=4f8b6fcd-5508-48fd-9b2f-98308ad1b0c4 | 出發日有排定保養的電梯 → 自動改走別的出口 |
| 4 | 臺北捷運車站無障礙設施異常公告 | https://data.taipei/dataset/detail?id=d884a9c6-f86c-4854-8da7-e6516ddbe612 | 尚未修復的異常 |
| 5 | 臺北捷運系統相鄰兩站間之行駛時間、停靠站時間 | https://data.taipei/dataset/detail?id=513e97fe-6a98-4a0d-b7dc-11122c8638d4 | 路線規劃與預計時間 |
| 6 | 臺北捷運轉乘車站轉乘步行時間 | https://data.taipei/dataset/detail?id=782c2b71-8f5a-4575-9bf2-e86999be2863 | 轉乘時間 |

**目的地（「去一個地方」可以直接說地點名稱）**

| # | 資料名稱 | 連結 |
|---|---|---|
| 7 | 臺北市公私立醫院 | https://data.taipei/dataset/detail?id=b02cd6b2-79be-4d7f-ae78-305b2af668f5 |
| 8 | 臺北市立聯合醫院門診進度查詢 | https://data.taipei/dataset/detail?id=8ee49ff0-600b-4e5a-81b2-41f712c5c801 |
| 9 | 臺北市公園基本資料 | https://data.taipei/dataset/detail?id=ea732fb5-4bec-4be7-93f2-8ab91e74a6c6 |
| 10 | 臺北市立圖書館各分館暨民眾閱覽室 | https://data.taipei/dataset/detail?id=43772803-6504-469c-894d-35904342a53b |
| 11 | 臺北市各區運動中心 | https://data.taipei/dataset/detail?id=80be7612-593f-4795-9935-a10ce0f7b75b |
| 12 | 臺北市政府各機關學校聯絡資訊 | https://data.taipei/dataset/detail?id=6b99dd93-9c63-43c9-96eb-0bfffce97217 |
| 13 | 臺北市就業服務處聯絡資訊 | https://data.taipei/dataset/detail?id=67e8ddde-3cbb-4946-bf16-73774abcd1b9 |

**出站之後（最後一段路）**

| # | 資料名稱 | 連結 |
|---|---|---|
| 14 | 臺北市人行道固定設施物_無障礙斜坡道 | https://data.taipei/dataset/detail?id=8ab0c662-b560-4310-a825-001ae7fdc524 |
| 15 | 臺北市人行道固定設施物_人行道範圍圖 | https://data.taipei/dataset/detail?id=715d3a83-8445-4496-b6bf-b0900538b7e7 |
| 16 | 臺北市 今日施工資訊 | https://data.taipei/dataset/detail?id=c208dabd-2da0-4e6d-8dbd-a004b9782b0a |
| 17 | 臺北市公園無障礙出入口點位 | https://data.taipei/dataset/detail?id=5a7258c2-5ded-4149-8664-ae10903fe372 |

**地名縮寫（北車、榮總、松菸…）與底圖**

| # | 資料名稱 | 連結 | 授權 |
|---|---|---|---|
| 18 | 內政部 臺灣地區地名資料_具有地標意義公共設施類 | https://data.gov.tw/dataset/40454 | 政府資料開放授權條款第 1 版 |
| 19 | 國土測繪中心 臺灣通用電子地圖（EMAP WMTS） | https://wmts.nlsc.gov.tw/wmts/ | 政府資料開放授權條款 |
| 20 | Wikidata（車站與地標的別名） | https://www.wikidata.org/ | CC0 1.0 |
| 21 | OpenStreetMap（short_name／alt_name；區公所、聯合醫院座標） | https://www.openstreetmap.org/copyright | ODbL 1.0，© OpenStreetMap contributors |

**沒有用到模擬資料。** 不是開放資料的部分：「市民會怎麼說」的例句、151 個手寫縮寫（例：故宮 → 士林站）由團隊整理；服務按鈕連到的是官方網頁（1999、復康巴士、捷運無障礙說明等），不是資料集。

</details>

## 二、AI 使用聲明 / AI Usage Declaration

### 1. 使用到的 AI 模型

**App 執行時（全部在手機上，不呼叫任何雲端模型）**

| 項目 | 內容 |
|---|---|
| 語意搜尋 | Google EmbeddingGemma 2 Text 270M（文字向量模型，不是生成式 LLM）；int4 量化（QAT）；`.litertlm` 157 MB；LiteRT-LM（`flutter_edge_ai` 2.5.5 + `flutter_edge_ai_litertlm` 1.19.1）CPU 推論；Apache-2.0；[來源](https://huggingface.co/litert-community/embeddinggemma-2-text-270m-litert-lm)，修訂版 `9be6e8b90982095dc05c2bd162e4b954ee4dbac7` |
| 語音辨識 | 手機系統元件：Android 用 Google 裝置端辨識（SODA，中文（台灣）語言包 `cmn-Hant-TW`）；iOS 用 Apple Speech 框架（`requiresOnDeviceRecognition`） |
| 朗讀 | 手機系統語音（Android TTS／iOS AVSpeechSynthesizer），只用離線語音 |
| 一般瀏覽器版（不在 App 內） | `Xenova/multilingual-e5-small`（transformers.js），只在電腦瀏覽器開網頁時使用 |

**開發時**

- Claude：Claude Code（Claude Opus 5.5），開發主要工具
- ChatGPT：無
- Gemini：無
- 影像生成：無（圖示為手寫 SVG）

### 2. 使用範圍

- **程式碼產生**：大部分程式碼由 Claude Code 產生，包括 App 的自訂 handler、輔助層 `tp-a11y.js`、捷伴微服務的路線規劃與畫面。組員負責需求、功能取捨、設計決策、審查與實機測試。
- **研究與資料整理**：開放資料欄位查核、裝置端模型選型與量測（比較紀錄在 `tool/semantic_search/`）
- **測試**：自動檢查腳本（無障礙 axe-core、行為、離線、語意搜尋保留題組）
- **文字**：README、提案文字的初稿與潤飾
- **UI/UX**：配色與元件沿用城市通設計規範（主色 `#5AB4C5`）；Claude Code 協助版面調整、圖示繪製與無障礙檢查。

### 3. AI 產生內容如何被驗證或修改

- **自動測試**：網頁有無障礙（WCAG 2.2 AA、對比 7:1、觸控目標 ≥ 64px）、行為（65 項）、離線（封鎖所有對外連線）等檢查；App 有 Dart 單元測試，JS 與 Dart 兩份搜尋邏輯用同一份標準答案逐題比對。
- **保留題組驗證模型**：語意搜尋的參數只用開發題組調整，定案後才用另一組 19 題量測一次（只用規則第一名答對 9/19，加上語意後 18/19）。
- **實機驗證**：Android 實機（Xiaomi、Android 16）在飛航模式下完整跑過語音辨識與主流程；iPhone 實機由組員測過編譯與語音輸入。
- **資料查核**：所有開放資料連結都用 data.taipei API 實際查過，不採用 AI 給的未驗證網址或欄位。
- **人工審查**：組員審閱 AI 產出的功能與文字，並在 Android 與 iPhone 實機上操作確認後才採用。

### 4. 與 AI 相關的限制或風險

- **語意搜尋可能排錯**：模型只負責排序，畫面會同時列出候選服務讓使用者確認；信心不夠時不硬猜，建議撥 1999。
- **語音辨識依賴手機系統**：Android 手機第一次要下載中文離線語音包（約 56 MB，需網路）；iOS 是否支援裝置端中文辨識依機型與系統版本而定。不支援時改用打字，不會退回雲端辨識。
- **舊手機限制**：語意模型在 Android 需要 Android 11 以上、arm64。
- **iOS 驗證範圍**：iPhone 上已確認可編譯、語音輸入可用；飛航模式下的完整流程與裝置端語意搜尋，目前只在 Android 實機驗證過。
- **資料時效**：開放資料在建置時打包，電梯保養排程需要定期重新建置（`npm run fetch:data`）才會更新；即時故障沒有開放資料。
- **隱私**：聲音和輸入的文字都不離開手機；開發時沒有把使用者個資或金鑰提供給 AI。

## 授權（AGPL-3.0）

本作品依競賽須知「智慧財產聲明」以 AGPL-3.0 授權，並無償、不可撤銷授權主辦單位及其所屬機關使用。全文見 [LICENSE](LICENSE)。本專案修改自臺北市政府 [taipei-doit/TownPass](https://github.com/taipei-doit/TownPass)（GPL-3.0），GPL-3.0 第 13 條允許與 AGPL-3.0 作品結合散布；原作者著作權標示保留。

```
捷伴：一路有聲，出站無礙 — accessible MRT companion, voice service search and accessibility layer for the TownPass app
Copyright (C) 2026 捷伴 contributors (OG-Matcha, Applause0219, KevensDreamLand, YUEYUE14, hsyisshy)

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```

裝置端模型、語音與第三方套件的完整揭露，見下方「找服務：裝置端語意搜尋」各節。

---

# What is Town Pass?

Town Pass is an open-source project developed by the Taipei City Government. With the growth of smart cities, the demand for digitalization in city management and citizen services continues to rise. As we enter a new digital era, our goal is to involve citizens in the process, combining third-party expertise and innovation to make digital life in Taipei more convenient.

Town Pass is not just an application; it is an open community project. Through open-source, every citizen can participate in the ideation, development, and optimization of the application. This not only enhances citizen engagement and satisfaction but also leverages collective intelligence to continuously improve the application, making it truly serve the people. Furthermore, we hope that various municipalities can widely adopt the open-source framework of Town Pass, integrate it with their existing municipal service systems, and quickly have their own applications to enhance digital governance.

Open source is a key driver of technological progress and social development. Through open-source, Town Pass will become an ever-evolving platform, attracting developers from all backgrounds to contribute. We welcome experts to submit code, report issues, provide suggestions, and even develop new features and creative ideas, working together to perfect Town Pass as we advance toward a smart city.

# Getting Started

We highly recommend to read through our [document](https://tpe-guideline.web.app/en/docs/) for more detail.

Here are some quick setup guide.

## Requirement

- [Flutter](https://docs.flutter.dev/get-started/install) or [FVM](https://fvm.app/documentation/getting-started/installation)
- [XCode](https://developer.apple.com/xcode/) (for iOS)
- [Android SDK](https://developer.android.com/studio/index.html) (for Android, with or without Android Studio)

## Build the Project

1. Get the packages project needed:

   ``` bash
   flutter pub get
   ```

2. Generate additional needed dart code for the project.

   ``` bash
   dart run build_runner build
   ```

3. You are all set now, Run the project from your IDE or the through the command line:

   ``` bash
   flutter run
   ```

# 找服務：裝置端語意搜尋（隊伍新增）

操作輔助層的「找服務」可以聽懂口語（「家裡水管爆了」「想帶狗出去透透氣」），不只比對關鍵字。
**推論全程在手機上，不呼叫任何雲端模型，飛航模式可用。** 模型載入中、失敗，或不在 App 內時，自動退回原本的規則搜尋，使用者看不到錯誤。

## 裝置端 AI 揭露

| 項目 | 內容 |
|---|---|
| 模型名稱 | EmbeddingGemma 2 Text 270M（文字向量模型，不是生成式 LLM） |
| 版本 | `litert-community/embeddinggemma-2-text-270m-litert-lm`，修訂版 `9be6e8b90982095dc05c2bd162e4b954ee4dbac7` |
| 檔案 | `embeddinggemma-2-text-270m.litertlm`（164,626,432 位元組），SHA-256 `2d079ee2f6f066b1f368e8d7c819f55214eaef1d0513b312321901f30ab286fb` |
| 量化格式 | int4 per-channel（QAT，量化感知訓練），Transformer 與 Embeddings 皆是（出處：上述固定修訂版的模型卡 Quantization Scheme 欄，文字版） |
| 輸入長度 | 向量用 `sentenceSimilarity` 任務，文件與問題同一顆模型、同一種用法；模型上限 1024 tokens，問題超過 200 字不送進模型 |
| 推論框架 | `flutter_edge_ai` 2.5.5 ＋ `flutter_edge_ai_litertlm` 1.19.1（Google LiteRT-LM），CPU 推論 |
| 來源 URL | https://huggingface.co/litert-community/embeddinggemma-2-text-270m-litert-lm |
| 授權 | Apache-2.0：轉換版 repo 與基礎模型 [google/embeddinggemma-2](https://huggingface.co/google/embeddinggemma-2) 的 model card 都標示 `license: apache-2.0`、不需登入（2026-11-08 以 Hugging Face API 核對）。不是舊版 EmbeddingGemma 的 Gemma Terms of Use |
| 廠牌 | Google（非中國廠牌；未使用 Qwen、DeepSeek、BGE 等） |

**App 裡只有這一顆向量模型。** 捷運陪伴微服務（`assets/web/mrt/`）的語音指令與目的地語意搜尋也透過 `embed` handler（`lib/util/web_message_handler/embed_message_handler.dart`）共用同一個已載入的實例；網頁原本自帶的 multilingual-e5-small 不再打包進 App（只留給一般瀏覽器部署）。選它的原因（同一組盲測題目比較 e5）：語音指令意圖正確率 81% 對 64%；找服務前 3 名兩者平手；目的地 60 句少對 3 句（都是保守回空，沒有配錯）。加上能和找服務共用同一份已載入的模型，網頁不必再帶 130 MB 的 e5 與 14 MB 的 WASM。

**語音辨識與朗讀（手機系統元件，不打包、不連雲端）**

| 項目 | 語音辨識（用講的） | 朗讀（唸給我聽） |
|---|---|---|
| 元件 | Android `SpeechRecognizer.createOnDeviceSpeechRecognizer`：Google 裝置端辨識（SODA，Android System Intelligence 提供） | Android 系統 TTS（`flutter_tts` 4.2.5（MIT）），只選已安裝、不需網路的語音 |
| 語言包 | 中文（台灣）`cmn-Hant-TW` v3056，約 56 MB；手機沒有時由 App 呼叫 `SpeechRecognizer.triggerModelDownload`（Android 13+）叫出系統下載視窗，下載一次（需網路），之後離線可用 | 系統內建語音 |
| 呼叫方式 | `speech_to_text` 7.5.0（BSD-3-Clause），`onDevice: true`；語言標籤一律送 `cmn-Hant-TW`（`lib/util/speech/voice_input.dart`） | `lib/util/web_message_handler/tts_message_handler.dart` |
| 不會做的事 | 不退回雲端辨識；沒有語言包就請使用者打字或下載 | 沒有離線語音就回錯誤，不改用雲端語音 |

實機驗證（2026-11-08，Xiaomi 2602EPTC0G、Android 16、飛航模式）：logcat 顯示 `SodaSpeechRecognizer: Offline recognizer - start detection`，說「台北車站」辨識成功。

iOS 走同一個 `speech_to_text`／`flutter_tts` 介面：辨識用 Apple Speech 框架並設定 `requiresOnDeviceRecognition = true`（只在手機上辨識，不送到 Apple 伺服器；裝置不支援時回錯誤，不改用雲端），語言包由 iOS 系統管理；朗讀用 `AVSpeechSynthesizer` 的系統語音。

模型檔不進 git。取得：`bash tool/semantic_search/fetch_model.sh`（固定修訂版並驗證 SHA-256，會放到 `assets/models/`）。
打包進 App 後，第一次啟動複製到 App 私有目錄再載入，不依賴執行時下載。

## 運作方式

1. 每個服務有團隊整理的「市民會怎麼說」例句（`tool/semantic_search/phrases.json`，不是官方資料），第一次啟動時在背景轉成向量並快取（快取鍵＝服務清單與例句＋模型版本＋用法）。
2. 使用者說一句話 → 網頁送 `service_rank` 給 App → App 回每個服務的相似度 → `tp-a11y.js` 的 `mergeRanking` 與規則分數合併排序。
3. **畫面只有一份（Flutter）**：首頁右下角的「找服務」浮動鈕，以及微服務網頁輔助選單裡的「找服務」（網頁會送 `open_find_service` 請 App 開同一個頁面），都是 `lib/page/find_service/`。網頁內建的搜尋頁只在一般瀏覽器（桌面開發）或舊版 App 沒回應時當備援。
   規則搜尋與合併邏輯目前在 JS 與 Dart 各有一份，以 `tool/semantic_search/parity.json`（JS 算出的標準答案）逐題比對防止漂移；改任一邊後執行 `node tool/semantic_search/make_parity.mjs` 並讓兩邊測試通過。
4. App 的 21 個服務全部參與；沒有入口的服務（`destinationUrl` 為空）標示「還沒開通」，按鈕改為撥 1999。

## 量測（`tool/semantic_search/`）

- 題目：`queries.json`（30 題，定參數時看過）、`queries_holdout.json`（22 題，參數定案後才量）。
- 重現：`bash tool/semantic_search/run_eval.sh`（需要 arm64 Android 裝置或模擬器）；基準：`node tool/semantic_search/baseline.mjs`。
- 結果與限制見 `tool/semantic_search/semantic-result.json`；`scores.json` 是模擬器上真模型算出的原始分數。

## 第三方套件（新增）

| 套件 | 版本 | 授權 | 用途 |
|---|---|---|---|
| flutter_edge_ai | 2.5.5（寫死） | MIT | 裝置端推論主套件 |
| flutter_edge_ai_litertlm | 1.19.1（寫死） | MIT | LiteRT-LM 引擎；建置時從 GitHub releases 下載原生函式庫並驗證 SHA-256 |
| path_provider | 2.1.6（寫死） | BSD-3 | 快取檔位置（原本就是間接相依） |
| background_downloader、connectivity_plus（＋ platform_interface）、genai_primitives、json_schema_builder、mutex | 見 `pubspec.lock` | BSD-3 | `flutter_edge_ai` 的間接相依 |
| large_file_handler | 0.5.2 | MIT | 把 165 MB 模型從 asset 串流複製到私有目錄 |
| decimal、rational | 見 `pubspec.lock` | Apache-2.0 | 間接相依 |
| nm | 0.5.0 | **MPL-2.0** | 間接相依（檔案層級的 copyleft，與 AGPL-3.0 專案可並用，已標註） |

Android：`minSdk` 改為 30、ABI 限 `arm64-v8a`（LiteRT 的要求；不支援 Android 10 以下）。iOS：`flutter_edge_ai_litertlm` 同樣支援 iOS（dart:ffi 呼叫 LiteRT-LM），語音用 Apple Speech 框架與 AVSpeechSynthesizer。比賽期間不 `pub upgrade`。

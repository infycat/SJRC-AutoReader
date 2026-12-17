<div align="center">

<img src="docs/assets/banner.zh.svg" alt="SJRC AutoReader —— 網頁、Android 與 Windows 客戶端" width="100%">

<h1><img src="docs/assets/banner.zh.svg" width="72" height="72" align="absmiddle" alt=""> SJRC AutoReader</h1>

**金閱閣校園版（SJRC 2.9.0）的協議忠實閱讀時數客戶端**

同一套行為契約、三個獨立成品。網頁套件附本機啟動器（需 Python 3）；端點與行為文件依據公開的
2.9.0 客戶端資料整理；儲存庫不散布完整反編譯來源樹。

<br>

[![最新版本](https://img.shields.io/github/v/release/infycat/SJRC-AutoReader?style=flat-square)](https://github.com/infycat/SJRC-AutoReader/releases)
![平台](https://img.shields.io/badge/平台-網頁%20%7C%20Android%20%7C%20Windows-43b7ff?style=flat-square)
![授權](https://img.shields.io/badge/授權-MIT-black?style=flat-square)

[English](README.en.md) · **繁體中文**

[下載](#-下載) · [運作方式](#-運作方式) · [文件](#-文件) · [建置](#-從源碼建置) · [常見問題](#-常見問題) · [貢獻](#-貢獻)

</div>

---

> [!WARNING]
> **僅供研究與個人學習。** 以自動化方式累積閱讀時數可能違反平台服務條款、學校
> 規定或兩者。帳號可能被限制或停權。本專案與 SJRC 無任何關聯，未獲授權或背書。
> 執行前請讀[法律與可接受使用](docs/zh/legal.md)。後果由使用者自負。

> [!NOTE]
> 這是**客戶端互通性專案**，不是書籍下載器。它只向 API 回報閱讀時間與頁面位置。
> 它**不會**下載書籍、請求 DRM 金鑰、解密內容、收集憑證，也不營運後端。反編譯
> 源碼描述了內容保護層，但不附帶任何金鑰素材。

---

## 系統需求

| 成品 | 需要 |
| --- | --- |
| 網頁套件 | Python 3（本機啟動器）與瀏覽器；頁面須以 HTTP 提供 |
| Android 套件 | Android 裝置（外殼 minSdk 23）；電郵 + 密碼登入 |
| Windows 套件 | Windows x64；未簽章，先驗證雜湊 |

## 📥 下載

每個平台提供完整 ZIP 套件，下載後先解壓縮。網頁套件包含 HTML、本機伺服器與
Windows 啟動 `.bat`；Android 與 Windows 套件則包含應用程式、說明、授權及校驗碼。

<table>
<tr>
<td align="center" width="33%">

### 🌐 網頁

[**下載網頁套件**](https://github.com/infycat/SJRC-AutoReader/releases/latest/download/SJRC-AutoReader-Web.zip)

<sub>HTML · 啟動 `.bat` · 本機伺服器 · 說明 · SHA256SUMS</sub>

</td>
<td align="center" width="33%">

### 📱 手機

[**下載 Android 套件**](https://github.com/infycat/SJRC-AutoReader/releases/latest/download/SJRC-AutoReader-Android.zip)

<sub>APK · 安裝說明 · 授權 · SHA256SUMS</sub>

</td>
<td align="center" width="33%">

### 💻 電腦

[**下載 Windows 套件**](https://github.com/infycat/SJRC-AutoReader/releases/latest/download/SJRC-AutoReader-Windows.zip)

<sub>EXE · 使用說明 · 授權 · SHA256SUMS</sub>

</td>
</tr>
</table>

每個 ZIP 旁都有 `.zip.sha256` 可驗證套件；解壓後，套件內的 `SHA256SUMS` 可驗證
其中所有檔案。網頁套件在 Windows 上雙擊 `Start-SJRC-AutoReader.bat` 即可啟動。

驗證下載套件（以網頁版為例）：

```bash
sha256sum -c SJRC-AutoReader-Web.zip.sha256  # Linux
shasum -a 256 -c SJRC-AutoReader-Web.zip.sha256  # macOS
```

Windows：執行 `certutil -hashfile SJRC-AutoReader-Web.zip SHA256`，再與 sidecar 內的值比較。

若雜湊不符，請停止並不要執行。各平台的解壓、安裝與卸載步驟見
[安裝](docs/zh/installation.md#驗證下載)。

---

## ⚡ 快速開始

### 網頁 · 最容易稽核

```bash
# 下載並解壓網頁套件後，Windows 雙擊 Start-SJRC-AutoReader.bat
# macOS/Linux 在套件資料夾執行：python3 serve_web.py
```

頁面必須用 HTTP 提供。`file://` 的 origin 是 `null`，會讓 Google Identity
Services 失敗。用 Google 登入，確認模擬模式沒勾，按**開始**。瀏覽器分頁必須
保持開啟。

**Google origin：** 在
[Google Cloud Console](https://console.cloud.google.com/apis/credentials) →
你的 OAuth client → **已授權的 JavaScript 來源** 加入
`http://localhost:8080`。scheme、host、port 與「結尾不能有斜線」都有影響。

### Android · 手機

1. 把 `phone/SJRC-AutoRead.apk` 複製到裝置。
2. 允許檔案管理器「安裝未知應用程式」。
3. 安裝、開啟，用**電郵 + 密碼**登入。
4. 按**開始**，盡量讓 App 保持在前景。

外殼套件是 `club.sjrc.autoread`（`minSdk 23`、`targetSdk 33`），不是官方
`club.sjrc.app`。Google 登入刻意不提供：Google 封鎖嵌入式 WebView 的 OAuth。
見 [Android 安裝](docs/zh/installation.md#android)。

### Windows · 原生

雙擊 `pc/SJRC_AutoReader.exe`。它沒有簽章，SmartScreen 可能警告；先驗證雜湊，
再選**仍要執行**。

登入方式：開臨時本機 Google 輔助頁，或貼上從瀏覽器工作階段複製的 access
token。設定與 token 存在 `HKCU\Software\SJRC\AutoReader`。見
[Windows 安裝](docs/zh/installation.md#windows)。

### 登入方式對照

| 方式 | 網頁 | 手機 | 電腦 |
|---|:---:|:---:|:---:|
| Google 帳號 | ✅ | ❌ | ✅ 本機登入頁 |
| 電郵 + 密碼 | ❌ | ✅ | ❌ |
| 驗證碼二次驗證 | ✅ | ✅ | ✅ |
| 貼上 access token | ❌ | ❌ | ✅ |

網頁版只用 Google；Android 外殼只用電郵密碼；Windows 支援本機 Google 輔助頁
與手動 token。三者都會在伺服器回 `ticket` 時走驗證碼流程。若帳號沒有密碼，
請先在原版 App 設定：**我的 → 密碼 → 修改**。

---

## ✨ 它做什麼

| | 行為 | 細節 |
|---|---|---|
| 💓 | **3 秒心跳** | 對齊官方客戶端：`setCountDownInterval(3000)`，`time: 3`（**秒**） |
| 📖 | **閱讀 session** | `start` 建立 `sessionId`；每次心跳與最後的 `end` 都用它 |
| 📄 | **翻頁** | 預設 20 秒；每次翻頁送 `POST /v1/client/reading-pos` |
| 📚 | **自動換書** | 讀完一本，從書架／首頁隨機選下一本 |
| 🎯 | **目標停止** | 累積時間達到設定時數就停 |
| 🛑 | **安全停止** | 手動停止、額度用完（`80008`）、剩餘 ≤20%（`-777777`）、連續四次心跳失敗（`-1001`） |
| 🧹 | **Session 清理** | 停止／關閉時送 `PATCH /reading-time/end {sessionId}` |
| 🔐 | **憑證留在本機** | Token 存在瀏覽器儲存、WebView 儲存或目前使用者的登錄檔 |
| 📦 | **零依賴** | Vanilla JS、WebView 外殼、靜態連結 C++ |
| 🧪 | **模擬模式** | 只跑 UI 與計數，不發任何請求 |

### 它明確不做的事

- ❌ 下載書籍檔案、圖片或 EPUB 內容
- ❌ 請求 `booksKey`、解密 DRM 或保存金鑰素材
- ❌ 使用後端、代理、中繼、分析 SDK 或當機回報
- ❌ 繞過認證、額度或帳號限制
- ❌ 保證學校允許自動化

---

## 🔁 運作方式

三個客戶端沒有共用程式碼，但實作同一套觀察到的契約。完整流程見
[架構](docs/zh/architecture.md#session-狀態機) 與 [API 參考](docs/zh/api.md)。

<img src="docs/assets/heartbeat-flow.zh.svg" alt="閱讀 session 時序：開始、每 3 秒心跳、每 20 秒翻頁、額度檢查與結束" width="100%">

```text
登入 ──► accessToken（+ refreshToken）
           │
           ▼
POST /v1/client/reading-time/start { bookId } ──► { sessionId, totalQuota, usedQuota }
           │
           ├── 每 3 秒：  PATCH /v1/client/reading-time { sessionId, time: 3 }
           ├── 每 20 秒： POST  /v1/client/reading-pos  { bookId, pos }
           └── 停止時：   PATCH /v1/client/reading-time/end { sessionId }
```

容易弄錯、而本儲存庫明確記錄的點：

| 陷阱 | 正確做法 |
|---|---|
| `time` 送毫秒 | 送**秒**。`3` 是三秒；`28800` 額度是 8 小時。 |
| `end` 送 `bookId` | 送 **`sessionId`**。官方客戶端送 `bookId`，得到 `80009`。 |
| 漏掉 `x-auth-schema` | 已認證路由送 `CLIENT`，登入／續期送 `PUBLIC`。 |
| 每個請求都掛 Bearer | 只在 `CLIENT` 且 token 非空時掛。 |
| 只用驗證碼 | 驗證碼需要 `pre-login` 的 `ticket`；ticket 是一次性的。 |
| 在 Android WebView 內用 Google | Google 封鎖（`disallowed_useragent`）；請用電郵密碼。 |

共用標頭是 `version: 2.9.0`、`x-current-platform: android`、
`x-current-locale: zh-HK`、`x-auth-schema` 與 `authorization`。API base 是
`https://api.sjrc.club/`；成功是 `code == 200 || code == 201`，不是只看 HTTP 200。

---

## 🗂 儲存庫結構

`web/`（單檔網頁應用）、`phone/`（Android WebView 外殼）、`pc/`（原生 Windows 客戶端）、`data/`（端點表與源碼統計）、`examples/`、`docs/`（17 篇雙語文件）、`scripts/`（檢查器與打包器）。任務導向的「我想改 X」索引見[程式碼地圖](docs/zh/code-map.md)；單一文件敘事總結見 [`CODE-OVERVIEW.md`](CODE-OVERVIEW.md)。


---

## 📚 文件

每一頁都有英文與繁體中文，結構相同。完整索引與閱讀路徑見[文件索引](docs/README.md)。

- **執行**：[快速開始](docs/zh/getting-started.md) · [安裝](docs/zh/installation.md) · [設定](docs/zh/configuration.md) · [使用](docs/zh/usage.md)
- **理解**：[架構](docs/zh/architecture.md) · [API 參考](docs/zh/api.md) · [程式碼地圖](docs/zh/code-map.md) · [逆向分析](docs/zh/reverse-engineering.md) · [名詞解釋](docs/zh/glossary.md)
- **建置、測試、發行**：[建置](docs/zh/building.md) · [測試](docs/zh/testing.md) · [發行流程](docs/zh/release.md)
- **信任與界線**：[安全](docs/zh/security.md) · [隱私](docs/zh/privacy.md) · [法律](docs/zh/legal.md)
- **協助與參考**：[疑難排解](docs/zh/troubleshooting.md) · [常見問題](docs/zh/faq.md)

機器可讀素材：[`data/api-endpoints.csv`](data/api-endpoints.csv) · [JSON](data/api-endpoints.json)（98 個方法、67 個唯一 `METHOD + path`）、[`data/api-endpoints-by-module.md`](data/api-endpoints-by-module.md)（按模組分類的端點表）、[`data/source-stats.json`](data/source-stats.json)、[`SHA256SUMS`](SHA256SUMS)。


---

## 🧱 從源碼建置

出貨二進位就是成品；重建是選項。各平台完整步驟（網頁檢查、Android 外殼修補與簽章、Windows 靜態連結）見[建置](docs/zh/building.md)。

```bash
make check        # 連結、文件對齊、JSON/CSV、雜湊、SVG/XML、秘密外洩
make serve        # 在 http://localhost:8080 提供網頁版
make package      # 可重現的 SJRC-AutoReader-Repo.zip + SHA256
```

檢查器離線執行，不連 SJRC API。CI 在每個 push 與 pull request 跑同一組檢查；見 [`.github/workflows/ci.yml`](.github/workflows/ci.yml)。


---

## 🔐 安全與隱私

| 問題 | 答案 |
|---|---|
| 有專案後端嗎？ | 沒有。客戶端直接連 `api.sjrc.club`。 |
| Token 存在哪？ | 網頁：`localStorage`；Android：WebView 儲存；Windows：`HKCU\Software\SJRC\AutoReader`。 |
| 有遙測嗎？ | 沒有。沒有分析、當機回報或遠端日誌。 |
| 會存密碼嗎？ | 不會。只用於一次登入請求，之後丟棄。 |
| 含書籍內容或 DRM 金鑰嗎？ | 沒有。內容層只作研究描述；硬編碼金鑰已替換為佔位符。 |
| 主要風險是什麼？ | 平台條款、帳號限制、裝置被入侵，以及來自非官方鏡像的未簽章二進位。 |

完整威脅模型見[安全](docs/zh/security.md)；資料清單與保留表見
[隱私](docs/zh/privacy.md)。安全性問題請依 [SECURITY.md](SECURITY.md) 私下回報。
不要在 issue 貼 token、密碼、驗證碼、電郵、校名或書名。

---

## ⚠️ 已知限制

- **快照，不是穩定 API。** 協議還原自 SJRC 2.9.0。未來版本可能改標頭、單位或路由。
- **網頁只有 Google。** 單檔網頁沒有電郵密碼表單；那條路徑在 Android 資產裡。
- **Android 對前景敏感。** 系統可能節流背景 timer；外殼在 `onStop` 會暫停迴圈。
- **Windows 沒有簽章。** SmartScreen 可能警告。在意的人請驗證雜湊或從源碼重建。
- **Android 外殼源碼不完整。** APK 內有六個類別，原始碼樹只有 manifest 與
  `MainActivity` 節錄。完整外殼請反組譯 `classes.dex`。
- **CI 不測真實 API。** 只檢查靜態性質，無法偵測伺服器端協議變更。

---

## ❓ 常見問題

<details>
<summary><b>為什麼網頁版沒有電郵密碼登入？</b></summary>

<br>

出貨的網頁用 Google Identity Services。電郵密碼流程實作在 Android 資產
（`phone/src/index.html`），因為外殼不能用 Google。要加進網頁是程式改動，不是
文件改動；見[程式碼地圖](docs/zh/code-map.md#網頁版)。

</details>

<details>
<summary><b>為什麼心跳是 3 秒？</b></summary>

<br>

官方 2.9.0 客戶端就是這樣：3000 ms 倒數間隔，`time` 送 3 **秒**。這不是本專案
的偏好。更快的間隔不會生出額度，只會增加錯誤機會。見
[逆向分析](docs/zh/reverse-engineering.md#心跳狀態機)。

</details>

<details>
<summary><b>Android 上 Google 說 <code>disallowed_useragent</code></b></summary>

<br>

Google 封鎖嵌入式 WebView 的 OAuth。請用電郵密碼表單。若帳號沒有密碼，請在
官方 SJRC App 設定。不要嘗試把 Google Identity Services 載進外殼；它刻意不支援。

</details>

<details>
<summary><b><code>end</code> 回 <code>80009</code></b></summary>

<br>

`80009` 表示伺服器找不到閱讀 session。最常見原因是送 `bookId` 而不是
`sessionId`。官方客戶端有這個 bug；本專案沒有照抄。見
[疑難排解](docs/zh/troubleshooting.md#end-回-80009)。

</details>

<details>
<summary><b>我的帳號安全嗎？</b></summary>

<br>

本專案不營運伺服器，也不會把憑證送到 SJRC API 以外的地方。主要風險是平台政策、
帳號限制與你自己的裝置安全。請用你能控制的裝置、驗證二進位雜湊，並在大量使用前
讀[法律](docs/zh/legal.md)。

</details>

更多答案：[常見問題](docs/zh/faq.md)。

---

## 🤝 貢獻

只要尊重專案界線，貢獻都歡迎。

- 先讀 [CONTRIBUTING.md](CONTRIBUTING.md) 與[行為準則](CODE_OF_CONDUCT.md)。
- 用 issue 表單回報 bug 或功能；附上成品、作業系統、確切錯誤碼與去識別化日誌。
- 英文與中文文件要保持結構對齊；`make check` 會檢查連結、對齊、資料一致性、
  校驗碼與意外外洩的秘密。
- 協議改動必須引用確切 smali 類別或公開 Swagger 操作。不要加入 DRM 規避、
  憑證收集，或會接收使用者 token 的後端。
- 安全性問題走 [SECURITY.md](SECURITY.md)，不要開公開 issue。

專案角色、決策方式與發行權限見 [GOVERNANCE.md](GOVERNANCE.md)。支援期望見
[SUPPORT.md](SUPPORT.md)。計畫中的工作見 [ROADMAP.md](ROADMAP.md)。

---

## 📜 授權與署名

原創程式碼與文件以 [MIT License](LICENSE) 釋出。SJRC 名稱、反編譯客戶端素材、
第三方程式碼與任何書籍內容仍屬各自權利人，**不在** MIT 授權範圍內。完整範圍與
移除流程見 [NOTICE.md](NOTICE.md)。

若在研究中引用本作品，請用 [CITATION.cff](CITATION.cff)。貢獻者列於
[AUTHORS.md](AUTHORS.md)。

<div align="center">

<sub>為協議研究而建，不是為了繞過平台。</sub>

<sub>⭐ 若這個儲存庫幫你理解了協議，歡迎加星 —— 這會讓稽核線索更容易被找到。</sub>

</div>

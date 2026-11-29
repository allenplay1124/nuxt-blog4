---
title: 【開源免費】DBX：支持 100+ 資料庫、AI 助手與 MCP，超輕量DB客戶端
summary: DBX 是以 Rust 與 Tauri 製作的輕量級資料庫客戶端，支援桌面版、Docker/Web、CLI 與 MCP。本文從安裝、第一個連線、AI Assistant、MCP 整合到安全限制，整理 DBX 能取代多少日常資料庫工具，以及哪些人適合嘗試。
image: /images/articles/2026-11-27-dbx-database-workbench/cover.png
pubDate: 2026-11-27 14:38
status: true
category: database
tags:
    - DBX
    - 資料庫
    - 開發工具
    - AI Agent
    - MCP
    - 開源
---

站長試過許多開源免費DB client，我之前試過 `DBeaver` 不過效能略差，而 `HeidiSQL` 只支援 Windows，`Beekeeper Studio` 和 `TablePlus` 則部份功能需要付費。 目前我找的解決方案就是 `DBX`, 除了基本 DB Client 功能，還有 AI Agent 功能。DBX 想解決的，就是把這些分散在不同工具裡的工作收斂成一個以 Rust 與 Tauri 製作的工作台。

如果你只是偶爾查一下 MySQL，DBX 不一定比既有工具更值得換；但如果你同時維護 MySQL、PostgreSQL、Redis、MongoDB，又希望 AI Agent 能安全地讀 Schema、跑查詢、產生 SQL，DBX 的 MCP 與 AI 整合會很有吸引力。

---

## DBX 是什麼？

DBX 是一個開源、輕量的資料庫與資料基礎設施工作台，授權為 Apache-2.0（[GitHub：t8y2/dbx](https://github.com/t8y2/dbx)）。它把連線管理、物件瀏覽、SQL 編輯、資料修改、Schema 工具、專用工作區與自動化入口放進同一個介面。官方說明支援 100+ 資料庫與資料系統（[What is DBX?](https://dbxio.com/en/docs/what-is-dbx)、[Database Support](https://dbxio.com/en/docs/databases)），並提供桌面版、Docker/Web、CLI 與 MCP Server。

但「100+」應該理解為連線類型與資料系統範圍，而不是每個系統都有完全相同的功能。DBX 不會把所有系統硬塞進同一個 SQL 介面：關聯式資料庫使用查詢編輯器、資料表格與 Schema 工具；Redis、MongoDB、向量資料庫、消息佇列、etcd、ZooKeeper、Nacos 等則使用各自的工作區。

它的四種入口也各有用途：

- **桌面版**：本機開發、本地資料庫檔案、完整工作台
- **Docker / Web**：伺服器自托管、遠端瀏覽器存取
- **CLI**：終端、腳本、CI 與 Codex 等 Agent 工作流
- **MCP Server**：讓 Claude Code、Cursor、Windsurf、OpenCode 等 AI 客戶端使用 DBX 已設定的連線

> DBX 是資料庫客戶端，不是託管資料庫服務。它不會取代資料庫權限、稽核、備份或變更審核流程。

---

## 安裝與部署

### 桌面版

macOS 可用 Homebrew：

```bash
brew install --cask dbx
brew upgrade --cask dbx
```

Windows 可用 Scoop：

```powershell
scoop bucket add dbx https://github.com/t8y2/scoop-bucket
scoop install dbx
scoop update dbx
```

Linux 可用 Flatpak（來源為 FlatPark，非 Flathub）：

```bash
flatpak remote-add --if-not-exists flatpark https://dl.flatpark.org/flatpark.flatpakrepo
flatpak install flatpark com.dbxio.dbx
flatpak update com.dbxio.dbx
```

也可以從 GitHub Releases 下載 `.deb`、`.rpm`、`.AppImage`、`.dmg`、`.msi`。

### Docker / Web

Docker 適合在伺服器自托管 DBX，然後從瀏覽器開啟：

```bash
docker run -d \
  --pull=always \
  --name dbx \
  -p 4224:4224 \
  -v dbx-data:/app/data \
  -e DBX_PASSWORD=your-password \
  t8y2/dbx:latest
```

啟動後開啟 `http://localhost:4224`。`DBX_PASSWORD` 建議在正式環境設定；資料卷要保持持久，且不要把 DBX 當成無需權限保護的公開服務。

中国大陆可改用 `docker.cnb.cool/dbxio.com/dbx:latest`。Docker/Web 的檔案路徑屬於伺服器，不是瀏覽器所在電腦；SQLite、DuckDB、SQL 檔案與本地目錄要特別確認誰擁有該檔案。

### CLI

CLI 與 MCP 共用 DBX 的連線儲存與 SQL 安全規則：

```bash
npm install -g @dbx-app/cli
# 或
brew tap t8y2/tap
brew install dbx-cli
```

安裝後可執行：

```bash
dbx doctor
dbx capabilities
dbx connections list --json
dbx schema describe local users --json
dbx query local "select count(*) as total from users" --json
```

`dbx capabilities` 會列出哪些資料庫類型可直接查詢，哪些仍需要 DBX Desktop bridge 或對應的 Agent／JDBC runtime。

---

## 建立第一個連線

點擊側邊欄或工具列的 **New Connection**，選擇 MySQL、PostgreSQL、SQLite、Redis、MongoDB、DuckDB、ClickHouse、SQL Server、Oracle 等類型，填入 host、port、user、password、default database。SQLite、DuckDB、Access 則選擇本地檔案。

![DBX 建立連線：選擇 MySQL 與填寫連線資訊](/images/articles/2026-11-27-dbx-database-workbench/dbx-create-connect.png)

DBX 可解析多種常見連線 URL，例如 MySQL、PostgreSQL、Redis、MongoDB、ClickHouse、SQL Server、Oracle、Elasticsearch、Meilisearch、CouchDB、DM、GaussDB、openGauss、TDengine、Access。貼上 URL 後仍建議檢查解析出的欄位，特別是 SSL、schema 與權限範圍。

建立連線時可同時設定：

- **唯讀連線**：在核心查詢路徑阻擋可辨識的寫入，並隱藏或停用多個變更入口
- **生產環境保護**：標記整個連線或選定資料庫，每次寫入都需要新的明確確認
- **隧道／代理**：處理內網、跳板機、Web Gateway、SOCKS5/HTTP proxy

日常 SQL 工作流則包括元資料補全、格式化、選中執行、查詢歷史、多結果、執行計劃、虛擬滾動表格、篩選排序、行內編輯與 SQL 預覽。Schema 瀏覽支援物件樹、來源檢視、表結構、Schema Diff、ER 圖與欄位血緣。

安全性上，資料庫帳號權限仍是最終邊界。DBX 的唯讀與生產保護可降低誤操作，但不能取代資料庫最小權限、稽核、備份與團隊審核。

---

## AI Assistant：Ask 與 Agent

DBX 內建 AI Assistant，可設定 Claude、OpenAI、Gemini、DeepSeek、Qwen、MiniMax、Ollama、OpenAI Compatible、Anthropic Compatible 或自訂端點。桌面版也可呼叫本機已安裝並完成驗證的 Claude Code CLI、Codex CLI、Pi Coding Agent。

它有兩種模式：

| 模式 | 適合 | 執行行為 |
|---|---|---|
| Ask | 生成、解釋、最佳化、修正或翻譯 SQL | 不主動查詢資料庫 |
| Agent | 需要實際資料、Schema 檢查或迭代證據的請求 | 可列資料表、讀欄位、取樣資料、執行唯讀查詢；寫入需要明確確認 |

Agent 只有在原始請求明確要求真實資料或結果時才應執行查詢。若使用者只是要「寫一個查詢」，即使在 Agent 模式也應回傳 SQL，而不是直接執行。

AI 上下文可包含資料庫類型、連線名稱、database、schema、目前 SQL、錯誤、資料表與欄位、索引、外鍵、有限取樣資料、結果預覽與已儲存的 SQL 檔。在 prompt 中輸入 `@` 可搜尋資料表或 SQL 檔，例如 `@orders` 與 `@customers`。

Agent 預設最多 30 turns，API retry 預設 2 次（[AI Assistant](https://dbxio.com/en/docs/ai-assistant)）。生產資料庫上，Agent 不能取得自動寫入或 DDL 授權，只能將 SQL 交回編輯器供人工審查（[Production and Write Safety](https://dbxio.com/en/docs/production-safety)）。

---

## 用 MCP 接上 AI coding agent

MCP（Model Context Protocol）讓 AI 客戶端呼叫外部工具。DBX MCP 提供已設定的資料庫連線，讓 AI Agent 可以檢查 Schema、查詢資料，甚至在 DBX 中開啟結果，而不需要把連線字串或密碼貼到對話框。

安裝 MCP Server 目前官方較推薦原生安裝：

```bash
curl -fsSL https://dbxio.com/install-mcp | sh
```

Windows PowerShell：

```powershell
irm https://dbxio.com/install-mcp.ps1 | iex
```

npm 通道仍支援：

```bash
npm install -g @dbx-app/mcp-server
```

一般設定檔可使用：

```json
{
  "mcpServers": {
    "dbx": {
      "command": "npx",
      "args": ["-y", "@dbx-app/mcp-server"]
    }
  }
}
```

如果使用原生安裝器，應使用它輸出的絕對路徑，而不是 `~` 或裸 `dbx-mcp` 指令，因為 GUI 客戶端不一定會繼承 shell 的 PATH。

DBX MCP 提供 `dbx_list_connections`、`dbx_describe_table`、`dbx_execute_query`、`dbx_execute_batch`、`dbx_open_session` 等工具。權限集中在 **Settings → MCP** 管理：

- **Read only**：查詢與 metadata 讀取
- **Data read/write**：一般 insert、有效篩選的 update/delete、MongoDB/Redis 等受控寫入
- **Full access**：額外允許廣泛 mutation、DDL、`TRUNCATE` 與高風險管理命令

MCP 也支援連線 allowlist、資料庫範圍、工具 allowlist、唯讀連線、生產環境保護與資料庫帳號權限。這些限制在所有模式下都是上界，MCP 不能繞過。`dbx_open_table`、`dbx_execute_and_show` 等桌面 UI 工具則需要 DBX Desktop 正在執行。

若使用 DBX Web 或 Docker，可設定 `DBX_WEB_URL` 與 `DBX_WEB_PASSWORD`，讓 CLI 或 MCP 改用已部署的 Web backend。

---

## 安全與已知限制

DBX 目前的文件已明確把敏感值從舊版明文欄位與 JSON 設定移到加密的 Secret Store（[Data Security Upgrade and Migration](https://dbxio.com/en/docs/data-security-migration)）。若安裝版本已有連線、已儲存密碼、插件憑證、AI provider key、隧道或同步憑證，升級前應完成 **Data Security Upgrade**。

升級時需要注意：

- 先備份完整資料目錄，包括 `dbx.db`、WAL 檔、JSON 設定與 `.dbx`
- 不要只複製 `dbx.db` 到另一個作業系統；跨裝置應使用加密 Config Export/Import
- 保留原始加密金鑰；若金鑰遺失，舊密文可能無法解密
- CLI 與 standalone MCP 不會建立金鑰或執行 legacy data migration，需先透過 Desktop 或 `dbx-web` 完成遷移

這也代表 DBX 的安全性不能只看「介面上有唯讀按鈕」。最可靠的邊界仍是資料庫帳號本身沒有寫入權限，並搭配 DBX 的唯讀連線、生產環境保護與 MCP 權限。

其他限制也值得先知道：

- 100+ 是連線範圍，不代表所有資料庫都能使用全部高階功能
- JDBC、Agent、DuckDB、Oracle OCI 等可能需要額外 runtime、JRE 或廠商驅動
- Docker/Web 的檔案路徑屬於伺服器，不是瀏覽器所在電腦
- SQL 與命令分類是保守的，但不能取代伺服器端權限
- DBX 功能擴張很快，但成熟度與穩定性仍建議先用測試資料庫驗證

---

## DBX vs DBeaver、DataGrip、TablePlus

| 工具 | 適合 | DBX 的差異 |
|---|---|---|
| DBX | 多資料庫、AI 助手、MCP、CLI 自動化 | 免費開源，整合 AI 與自動化入口 |
| DBeaver | 廣泛資料庫支援、社群版免費 | 功能成熟，但介面與啟動通常較重 |
| DataGrip | SQL IDE 深度、JetBrains 生態 | 付費，SQL 編輯與重構能力強 |
| TablePlus | 輕量桌面體驗 | 部分功能需付費 |

DBX 不一定要立刻取代你正在用的工具。比較合理的判斷方式是：如果你需要成熟、少踩坑的 SQL IDE，DataGrip 或 DBeaver 仍可能更穩；如果你希望把多個資料庫、AI Agent、MCP 與 CLI 串成同一條工作流，DBX 的定位會更貼近需求。

---

## 適合誰，不適合誰

**適合**

- 同時維護 3 個以上不同資料庫的開發者
- 已訂閱 Claude Code、Codex 或使用 OpenCode，想讓 AI Agent 安全查詢資料庫
- 需要 Docker/Web 自托管，讓團隊共用資料庫客戶端
- 重視開源、跨平台與 CLI/MCP 自動化

**不適合**

- 只偶爾查單一資料庫，既有工具已經足夠
- 需要極度成熟、穩定的 SQL IDE，且不願意踩新工具的坑
- 團隊已深度綁定某家閉源 IDE，且不願切換
- 需要把所有資料庫都視為具備完整高階功能

---

## FAQ

### DBX 是免費的嗎？

DBX 是開源且免費的，官方 GitHub 專案授權為 Apache-2.0。部分 Agent/JDBC、DuckDB 或廠商驅動可能需要額外安裝元件，但核心工作台可免費使用。

### DBX 會取代資料庫權限嗎？

不會。DBX 的唯讀連線、生產環境保護與 MCP 權限都只是輔助控制。真正的權限邊界仍在資料庫帳號與伺服器端設定。

### 100+ 資料庫代表所有功能都可用嗎？

不是。100+ 是連線類型與資料系統範圍。進階功能會依驅動、協定、版本與 capability matrix 而不同，部分 SQL 引擎只支援查詢與瀏覽，不支援結構編輯、匯入或傳輸。

### DBX 可以用在生產資料庫嗎？

可以，但應搭配資料庫唯讀帳號、DBX 唯讀連線、生產環境保護、MCP Read only 與最小權限。若需要修改生產資料，應使用獨立的低權限帳號、檢視 SQL、保留備份與審核流程，並避免預設開放 MCP Full access。

---

## 小結

DBX 的真正賣點不是「又一個資料庫 GUI」，而是把資料庫客戶端變成 AI Agent 可以安全使用的工具。它適合想把 SQL、Schema、AI 與 MCP 串起來的人；但如果你需要成熟、少踩坑的 SQL IDE，仍建議先拿測試資料庫試一輪，再決定是否取代既有工具。

## 相關資源

- [DBX 官方文件：What is DBX?](https://dbxio.com/en/docs/what-is-dbx)
- [DBX 官方文件：Getting Started](https://dbxio.com/en/docs/getting-started)
- [DBX 官方文件：Database Support](https://dbxio.com/en/docs/databases)
- [DBX 官方文件：AI Assistant](https://dbxio.com/en/docs/ai-assistant)
- [DBX 官方文件：MCP Integration](https://dbxio.com/en/docs/mcp)
- [DBX 官方文件：Production and Write Safety](https://dbxio.com/en/docs/production-safety)
- [DBX 官方文件：Data Security Upgrade and Migration](https://dbxio.com/en/docs/data-security-migration)
- [GitHub：t8y2/dbx](https://github.com/t8y2/dbx)
- [GitHub Releases：t8y2/dbx](https://github.com/t8y2/dbx/releases)

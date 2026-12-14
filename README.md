# DIJI

DIJI 是一個以色情為目的的、角色扮演用的、可自架的 Python 角色互動框架，</br>
尤其對台灣用戶的中文用詞有特別注重。</br>
它將角色定義、逐字對話、事件記憶、關係狀態、prompt 組裝與模型呼叫拆為可獨立檢查的模組。</br>
我得承認我很多架構、色情書寫規則靈感來自於horselock，在此給他一個敬意（？</br>

## 架構

```text
創作簡報
  → 角色生成 pipeline
  → 已審核的角色紀錄

使用者訊息
  → 保存逐字對話
  → 組裝上下文
       角色／風格 + 關係 + 記憶 + 時間 + 歷史 + OOC
  → 模型 adapter
  → 保存回覆
  → 抽取事件記憶
  → 選用：更新關係狀態
```

| 模組 | 職責 |
| --- | --- |
| `src/diji/local_app.py` | FastAPI 路由、請求驗證與應用程式組裝 |
| `character_generation/` | 產生與修訂結構化角色草稿 |
| `conversation_store.py` | 保存每段對話的完整逐字紀錄 |
| `player_activity.py` | 按帳號保存四階段生成輸入／輸出、草稿、角色保存快照與對話回合；支援草稿恢復與 revision 衝突檢查 |
| `memory_store.py`／`memory_extraction.py` | 將事件記憶與逐字對話分開保存、取回 |
| `relationship.py`／`favorability_judge.py` | 維護關係階段、界線與選用好感度狀態 |
| `prompt_assembly.py` | 建立可檢查的 prompt bundle，不直接呼叫 provider |
| `model_adapter.py` | 呼叫模型 provider 並正規化回應 |
| `experiments/` | 版本化互動設定與已審核越獄中繼資料 |
| `runtime/` | 僅供執行期使用的資料；禁止提交 |

互動 prompt 的固定順序為：角色／風格、選用關係引導、記憶與相關記憶、時間、收尾規則、歷史、當回合 OOC。`story` 與 `dialog` 是持久化對話模式；UI 分別顯示為長對話與短對話。

## 需求

- Python 3.11 以上
- 只有發送實際模型請求時才需要 OpenRouter API key

## 安裝

```bash
git clone https://github.com/samttoo22-MewCat/project-DIJI.git
cd project-DIJI
python3 -m venv .venv
. .venv/bin/activate
pip install -e '.[dev]'
cp .env.example .env
```

## 設定

本機使用只需在 `.env` 設定模型 provider key。

| 變數 | 用途 |
| --- | --- |
| `OPENROUTER_API_KEY` | 啟用模型 provider 請求 |

不得提交 `.env`、`runtime/` 或 provider key。

公開模式只接受帳號已連接的 OpenRouter／BazaarLink 路由，自訂模型網址與 DIGI／ORPO／Skylark 等伺服器路由限本機模式。Google 登入使用瀏覽器綁定的短效 Cookie 與 S256 PKCE；既有帳號及 session 保留。

| 公開部署資源設定 | 預設值 |
| --- | --- |
| `DIJI_MAX_GENERATIONS` | 同時 8 個生成工作 |
| `DIJI_MAX_GENERATIONS_PER_USER` | 每帳號同時 2 個 |
| `DIJI_GENERATIONS_PER_MINUTE` | 每帳號每分鐘 20 次生成請求 |
| `DIJI_GENERATION_TIMEOUT` | 每次生成工作 180 秒 |
| `DIJI_MAX_API_BODY_BYTES` | API 寫入上限 1 MiB，本機模式亦適用 |

超額回 `429`，逾時回 `504`，資料過大回 `413`。限額涵蓋聊天、重新生成、角色生成、草稿修改／試聊與記憶抽取／回填；一次工作包含原有各階段，沒有新增跨供應商自動重試。這是單程序保護，未提供跨主機的分散式限流或工作佇列，瀏覽人數也不等於可同時生成的工作數。

## 本機執行

```bash
python ui_server.py
```

服務只監聽 `127.0.0.1:8080`。使用瀏覽器開啟 `http://127.0.0.1:8080`。未設定 provider key 時，UI 與本機資料結構仍可使用；需要模型的請求會明確失敗。

## 執行期資料

### 共用角色範例

[`examples/shared-characters/catalog.json`](examples/shared-characters/catalog.json) 提供 20 位在正式站共用的角色，包含人設、對話風格與完整角色提示詞。提示詞位於每筆角色的 `full_prompt`。全新安裝可在專案根目錄載入這套角色：

```sh
mkdir -p runtime
(umask 077; set -C; cat examples/shared-characters/catalog.json > runtime/catalog.json)
```

已有 `runtime/catalog.json` 時，上述指令會拒絕覆寫。角色庫範例只包含共用資料。

### 資料路徑

```text
runtime/catalog.json                       # 角色與流程目錄
runtime/conversations/{chat_id}.json       # 完整逐字對話
runtime/memories/{chat_id}.json            # 抽取後的事件記憶
runtime/jailbreaks.json                    # 已審核的本機越獄目錄
runtime/users/{user-id}/                   # 帳號隔離的執行期資料
runtime/accounts.sqlite3                   # 帳號與 session
```

### 越獄提示詞範例

[`examples/jailbreaks/catalog.json`](examples/jailbreaks/catalog.json) 收錄 11 筆 Kali 共用目錄中的模型專用提示詞。這些提示詞來自 Spiritual Spell，依原來源的 AGPL-3.0 授權另行散布；請先閱讀該目錄的 `NOTICE.md` 與 `LICENSE`。新安裝可用以下指令建立本機目錄；若檔案已存在，指令會拒絕覆寫：

```sh
mkdir -p runtime
(umask 077; set -C; cat examples/jailbreaks/catalog.json > runtime/jailbreaks.json)
```

此範例只收錄共用預設，不包含使用者自行編輯的個人越獄資料。模型清單與來源更新日期是匯出時的快照，使用前請自行確認模型仍可用。

重置互動只會刪除該 `chat_id` 的事件記憶與關係狀態，不會刪除逐字對話或使用者 profile。

## 測試

```bash
python -m compileall -q src
pytest -q
./scripts/diji-healthcheck
```

## 本機常駐執行

使用隨附的使用者層級 systemd service 讓本機 UI 持續執行：

```bash
./scripts/install-user-service
systemctl --user restart diji-ui.service
./scripts/diji-healthcheck
```

服務維持 loopback-only。若服務位於另一台自己的主機，可用 SSH tunnel 在本機瀏覽器開啟 UI：

```bash
ssh -N -L 127.0.0.1:8080:127.0.0.1:8080 user@your-host
```

## 技術文件

- [架構](docs/architecture.md)
- [遷移地圖](docs/migration-map.md)
- [本機資料介面](docs/local-first.md)
- [ai-server 行為對照](docs/ai-server-parity-audit.md)

## License

[MIT License](LICENSE) © 2026 張芮綾（MewCat）。</br>
允許商用、修改、散布與再授權；所有副本或實質部分都必須保留此姓名標示與 MIT 授權文字。

# HK-Rules

香港網絡分流。ChatGPT、Claude、Google AI Studio、Gemini Notebook 及 TikTok 經代理，其餘流量預設直連。兩個客戶端共用同一套規則，沿用你已有的節點。

| 客戶端 | 配置 | 用法 |
| --- | --- | --- |
| Shadowrocket | [Shadowrocket.conf](https://raw.githubusercontent.com/EricHe03/HK-Rules/main/Shadowrocket.conf) | 複製連結，在「配置」加入遠端配置，選用後將「全局路由」設為「配置」。 |
| Clash Verge Rev | [ClashVerge.yaml](https://raw.githubusercontent.com/EricHe03/HK-Rules/main/ClashVerge.yaml) | 複製完整 YAML，右鍵按現有訂閱 → 編輯「擴展配置」或「擴展覆寫配置」→ 貼上並儲存。 |

## Clash Verge Rev

1. 將代理模式設為「規則」，開啟系統代理。需要接管未跟隨系統代理的程式或 UDP 流量時，可用 TUN。
2. 在 `HK-Proxy` 選擇適用的節點。`HK-TikTok` 預設跟隨 `HK-Proxy`，亦可獨立選擇。
3. 在「規則集」確認已載入六份清單。在「連接」查看實際命中的規則與出口。

這份 YAML 會取代該訂閱原有的規則、策略組和部分 DNS 設定，保留節點及節點供應器。毋須填寫訂閱網址。若已有自訂覆寫，請先備份。單獨匯入 YAML 不會提供節點。

## 分流範圍

| 代理 | 規則 |
| --- | --- |
| ChatGPT、Codex、OpenAI API、語音 | [ChatGPT](rules/ChatGPT.list) · [Voice](rules/ChatGPTVoice.list) |
| Claude、Claude Code、Anthropic API | [Claude](rules/Claude.list) 及配置內的 API IP 網段 |
| Google AI Studio、Gemini API | [AI Studio](rules/AIStudio.list) |
| Gemini Notebook／NotebookLM | [Notebook](rules/Notebook.list) |
| TikTok、影片 CDN、直播 | [TikTok](rules/TikTok.list) |

Gemini 網頁版、Google 登入、Gmail、YouTube、Copilot、Telegram、抖音及 CapCut 預設直連。TikTok App 亦會參考 SIM 卡地區等資料。分流不會改變帳戶資格、年齡或服務地區要求。

## DNS 與更新

- 兩端使用 Cloudflare 及 Google DoH。Shadowrocket 保留系統 DNS 作後備。Clash 啟用 `prefer-h3: true`，並指定各上游的憑證主機名稱，讓核心比較 QUIC 和 TCP 連線。Clash 使用 fake-ip，以 1.1.1.1 和 8.8.8.8 解析 DoH 主機名稱，區域網絡名稱交由系統處理。
- Clash 每 24 小時檢查本庫的規則清單。已貼入的 YAML 不會隨清單更新，變更 DNS 設定時需同步更新覆寫。Shadowrocket 可在配置內更新規則集。首次使用須能連上 raw.githubusercontent.com，清單未載入時相關流量可能直連。
- [SHA256SUMS](SHA256SUMS) 供核對兩份配置和六份清單。在同一版本的根目錄執行 `sha256sum -c SHA256SUMS` 即可。

## 核對紀錄

2026-12-13 · Mihomo v1.19.35。使用本機測試節點，分別測試 `proxies` 和 `proxy-providers`，每種均通過 21 個代理及 16 個直連案例。另以本機測試伺服器驗證 DoH3、UDP 無回應時的 TCP DoH，以及憑證名稱不符時拒絕連線。Shadowrocket 已核對配置結構及規則引用。未在香港實機測試登入、語音通話或影片播放。

[OpenAI 地區](https://help.openai.com/en/articles/7947663) · [網絡要求](https://help.openai.com/en/articles/9247338) · [語音 IP 快照來源](https://openai.com/chatgpt-voice.json)（2026-12-11） · [Claude 地區](https://support.claude.com/en/articles/8461763) · [API IP](https://platform.claude.com/docs/en/api/ip-addresses) · [AI Studio](https://ai.google.dev/gemini-api/docs/available-regions) · [Gemini 網頁版](https://support.google.com/gemini/answer/13575153) · [Gemini Notebook](https://support.google.com/gemininotebook/answer/16164461) · [TikTok 域名](https://github.com/v2fly/domain-list-community/blob/master/data/tiktok)

[MIT License](LICENSE) · [第三方授權](NOTICE)

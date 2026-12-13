# HK-Rules

適用於香港網絡環境的 Shadowrocket 及 Clash Verge Rev 分流配置。指定服務經代理連線，其餘流量預設直連。

## Configuration

| 客戶端 | 配置檔案 | 匯入方式 |
| --- | --- | --- |
| Shadowrocket | [Shadowrocket.conf](https://raw.githubusercontent.com/EricHe03/HK-Rules/main/Shadowrocket.conf) | 複製連結，加入遠端配置 |
| Clash Verge Rev | [ClashVerge.yaml](https://raw.githubusercontent.com/EricHe03/HK-Rules/main/ClashVerge.yaml) | 複製 YAML 全文，貼入訂閱的擴展配置 |

## Features

- 兩個客戶端共用六份遠端規則集，按域名及 IP 分流。
- 使用 Cloudflare 及 Google DNS over HTTPS。Clash Verge Rev 優先嘗試 HTTP/3，Shadowrocket 保留系統 DNS 作後備。
- Clash Verge Rev 支援為 TikTok 獨立選擇代理節點。

## Rules

| 服務 | Shadowrocket | Clash Verge Rev |
| --- | --- | --- |
| [ChatGPT、Codex、OpenAI API](rules/ChatGPT.list) | `PROXY` | `HK-Proxy` |
| [ChatGPT Voice](rules/ChatGPTVoice.list) | `PROXY` | `HK-Proxy` |
| [Claude、Claude Code、Anthropic API](rules/Claude.list) | `PROXY` | `HK-Proxy` |
| [Google AI Studio、Gemini API](rules/AIStudio.list) | `PROXY` | `HK-Proxy` |
| [Gemini Notebook／NotebookLM](rules/Notebook.list) | `PROXY` | `HK-Proxy` |
| [TikTok](rules/TikTok.list) | `PROXY` | `HK-TikTok` |
| Gemini 網頁版及其他未匹配流量 | `DIRECT` | `DIRECT` |

## Installation

### Shadowrocket

1. 複製上方 `Shadowrocket.conf` 的連結。
2. 前往「配置」，新增遠端配置並貼上連結。
3. 啟用配置，選擇代理節點，將「全局路由」設為「配置」。

### Clash Verge Rev

1. 複製上方 `ClashVerge.yaml` 的完整內容。
2. 在「訂閱」頁右鍵點選現有訂閱，開啟「編輯擴展配置」。
3. 貼上 YAML 並儲存，將代理模式設為「規則」。
4. 在 `HK-Proxy` 選擇節點。`HK-TikTok` 預設跟隨 `HK-Proxy`。

覆寫會取代原有分流規則、策略組及部分 DNS 設定。節點由原訂閱提供，毋須重新填寫訂閱網址。

## Updates

Shadowrocket 可在「配置」內更新規則集。Clash Verge Rev 每 24 小時檢查規則集更新。若 YAML 本身有改動，需重新貼入擴展配置。

[SHA-256 校驗碼](SHA256SUMS)

## License

[MIT](LICENSE) · [第三方授權](NOTICE)

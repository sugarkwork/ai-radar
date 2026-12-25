---
name: "Turb GPT Free Register"
genre: "coding-agent"
url: "https://github.com/myfanhua/turb-gpt-free-register"
repo: "myfanhua/turb-gpt-free-register"
license: "MIT"
stars: 2186
forks: 718
open_issues: 3
size_kb: 2292
language: "Python"
created: "2026-07-10"
updated: "2026-12-21"
archived: false
commits_30d: 15
commits_90d: 57
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Chenfacai0/status/2136308200244986355"]
fetched_at: "2026-12-25T19:13:42.153007+00:00"
---

# Turb GPT Free Register

## 出来ること

- ChatGPTアカウント登録とCodex OAuth認可を自動化するツール。READMEではprotocol、RoxyBrowser、CloakBrowser、Browser Use Cloud、Skyvernの登録ドライバーと、CLI・ローカルWebUIを案内しています。WebUIはタスクの起動、ログ表示、アカウント・メールプール・Codex資格情報の管理に対応すると説明されています。

## 目的・背景

- READMEでは、登録処理とCodex OAuth認可をまとめて扱い、複数のメール取得方式やブラウザー実行方式を選べるようにしたプロジェクトと説明されています。作者はxiaoguzuiniu/gpt-free-registerを基に改造・拡張したと記載しています。

## 依存関係

- READMEにある導入手順は `python -m pip install -r requirements.txt`。純プロトコルHTTPクライアントとして `curl_cffi` または `wreq` を選択可能で、`wreq` はPython 3.11以上が必要とされています。ブラウザー登録ドライバーにはRoxyBrowser、CloakBrowser、Browser Use Cloud、Skyvernなどの構成が記載されています。

## 実行条件

- CLIまたはローカルWebUIで利用します。READMEによると、`wreq` の利用にはPython 3.11以上が必要で、それ未満では `curl_cffi` を使うよう案内されています。純プロトコルHTTPクライアントはJavaScriptやTurnstileの対話型検証を実行せず、切り替えてもCF 403の解消は保証されないと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、リポジトリの依存関係を `python -m pip install -r requirements.txt` で導入し、設定で登録ドライバーと必要なメール取得方式を選んでCLIまたはローカルWebUIから実行することです。純プロトコルHTTPクライアントを選ぶ場合はWebUIの「配置 → 协议配置 → 纯协议 HTTP 客户端」から `curl_cffi` または `wreq` を選択するか、`.env` に `PROTOCOL_HTTP_CLIENT="wreq"` などを設定します。

## 変更履歴

- 2026-12-25: 初回登録

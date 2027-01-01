---
name: "AKTools"
genre: "mcp-server"
url: "https://github.com/akfamily/aktools"
flags: ["unverified"]
risk_notes: "データはAKShare経由で上流サイトから取得され、READMEは上流サイトの変更に伴いデータインターフェースが頻繁に更新されると説明している。個々のデータ源・インターフェースの正確性や継続利用条件は別途確認が必要。"
repo: "akfamily/aktools"
stars: 1623
forks: 264
open_issues: 0
size_kb: 3602
language: "Python"
created: "2019-12-17"
updated: "2026-12-31"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Cloud2005n/status/2137877793048510732"]
fetched_at: "2027-01-01T15:00:14.715232+00:00"
---

# AKTools

## 出来ること

- 公式READMEによると、AKToolsはAKShareの金融データインターフェースをHTTP APIまたはMCPサーバー経由で利用できるようにする。MCPではインターフェース検索、パラメータ確認、データ取得のツールが用意されている。README記載の機能説明であり、独立した性能評価ではない。

## 目的・背景

- AKShareのデータをHTTP経由で取得し、対応するAIアシスタントからも利用するためのサービスとしてREADMEに説明されている。AKTools自体はデータを加工せず、HTTPリクエストをAKShareのインターフェース呼び出しに変換すると記載されている。

## 依存関係

- AIアシスタントからMCPで使う手順ではuvのインストールが必要。READMEは初回起動時にuvxがAKShare等の依存関係をダウンロードすると説明している。HTTP APIとして使う場合はaktoolsをpipでインストールする手順が示されている。

## 実行条件

- README記載の要件は64 bit版Python 3.11.5以上。MCP設定例では `uvx --from aktools aktools-mcp` を実行する。HTTP APIは `pip install aktools` 後に `python -m aktools` で起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AIアシスタントのMCP設定に `{"mcpServers":{"aktools":{"command":"uvx","args":["--from","aktools","aktools-mcp"]}}}` を追加し、アシスタントを再起動する。Codex向けには `codex mcp add aktools -- uvx --from aktools aktools-mcp` の例もREADMEにある。設定後、インターフェース検索、パラメータ確認、データ取得を依頼できる。

## 変更履歴

- 2027-01-01: 初回登録

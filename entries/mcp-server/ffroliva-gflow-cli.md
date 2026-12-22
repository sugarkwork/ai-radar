---
name: "gflow-cli"
genre: "mcp-server"
url: "https://github.com/ffroliva/gflow-cli"
flags: ["unverified"]
risk_notes: "Google Flowの生成には自身のアカウントのクレジットを使用する。4K動画アップスケールの直接通信経路はREADME上でも未測定。"
repo: "ffroliva/gflow-cli"
stars: 2449
forks: 309
open_issues: 97
size_kb: 44111
language: "Python"
created: "2026-05-09"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okapi_fukugyo/status/2134442597364228376"]
fetched_at: "2026-12-21T13:52:07.089409+00:00"
---

# gflow-cli

## 出来ること

- READMEによると、Veo 3.1・Omniの動画生成とNano Bananaの画像生成をCLIやMCP経由で操作できる。Codex、Claude Code、Claude Desktop、Cursor、VS Codeなどとの連携を想定。画像・動画のアップスケールも提供する。

## 目的・背景

- Google Flowの生成処理をエージェントやスクリプトから自動化する。生成料金には利用者自身のGoogleアカウントのFlowクレジットを使用する。

## 依存関係

- Google Flowアカウントと生成用クレジットが必要。READMEはuvによるPyPIからのインストールを案内する。

## 実行条件

- README記載の対応OSはmacOS、Windows、Linux。コマンドや生成設定によってブラウザーのヘッドレス動作または画面表示が必要。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドでインストールする。

```sh
uv tool install gflow-cli
```

導入後は `gflow` をCLIとして利用する。MCP連携は公式ドキュメントを参照。

## 変更履歴

- 2026-12-22: 初回登録

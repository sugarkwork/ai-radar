---
name: "typryx"
genre: "agent-framework"
url: "https://github.com/TAIPANBOX/typryx"
repo: "TAIPANBOX/typryx"
license: "Apache-2.0"
stars: 0
language: "Go"
created: "2026-09-25"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 100
size_kb: 1024
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134280205610950672"]
fetched_at: "2026-12-21T20:13:18.444860+00:00"
---

# typryx

## 出来ること

- 公式READMEによると、typryxはHTTPとMCP経由で質問を受け、`choice`、`score`、またはyes/no形式の`noul`と確率を返すサービス。回答と拒否を改ざん検知可能な記録に残し、テンプレートで指定したフィールドだけをバックエンドへ送る仕組みを説明している。READMEは速度・価格・モデル精度の保証をしていない。

## 目的・背景

- READMEでは、文章による判断回答はポリシーで閾値判定したり、費用を管理したり、後から実際の結果と照合したりしにくいため、確率付きの型付き回答を使う設計として説明されている。これはプロジェクトの説明であり、独立した性能評価ではない。

## 依存関係

- READMEのバッジは直接依存が1つと記載しているが、添付本文では依存パッケージ名を確認できない。

## 実行条件

- READMEはGo 1.27を掲示し、`TYPRYX_BACKEND`を必須設定として説明している。バックエンドには決定的な`stub`、OpenAI互換サーバー向けの`openai-logprobs`などがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Go 1.27環境で `go install github.com/TAIPANBOX/typryx/cmd/typryx@v0.7.2` を実行する。README記載の別手順は、公式リポジトリをcloneして `go build ./cmd/typryx` を実行し、続けて `./typryx templates check examples/templates` を行う方法。

## 変更履歴

- 2026-12-22: 初回登録

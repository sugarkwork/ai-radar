---
name: "smol"
genre: "coding-agent"
url: "https://github.com/smol-env/smol"
repo: "smol-env/smol"
license: "Apache-2.0"
stars: 143
language: "Python"
created: "2026-08-01"
updated: "2026-08-15"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15
archived: false
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134637201740755020"]
fetched_at: "2026-12-20T21:51:38.836952+00:00"
---

# smol

## 出来ること

- Python版はリトライ、コンテキスト圧縮、シェル出力の切り詰めを備える。Go、Clojure、PHPにも基本ループの実装がある。モデルが要求したコマンドはshで直接実行される。

## 目的・背景

- 作者は小さなエージェント実装の理解と改変を目的としている。READMEにはコンテキスト管理や権限委譲を考察するための質問がある。

## 依存関係

- OpenAI Responses API互換エンドポイントが必要。行編集と履歴には任意でrlwrapを使用できる。認証情報はsmol自身が追加しないため、必要に応じて外部プロキシで処理する。

## 実行条件

- Python版はpython3、Go版はgoコマンドを使用する。到達可能な互換エンドポイントを指定する。シェルコマンドを直接実行するため、権限を制限した環境での利用に注意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `python3 smol.py <endpoint URL>` を実行し、`>` に入力する。空入力またはCtrl+Dで終了する。Go版は `go run golf/smol.go <endpoint URL>`。

## 変更履歴

- 2026-12-20: 初回登録

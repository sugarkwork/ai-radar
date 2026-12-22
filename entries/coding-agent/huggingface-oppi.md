---
name: "oppi"
genre: "coding-agent"
url: "https://github.com/huggingface/oppi"
repo: "huggingface/oppi"
license: "Apache-2.0"
language: "TypeScript"
created: "2026-11-27"
updated: "2026-12-21"
forks: 11
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 103
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク上の比較値やテスト結果はREADMEの作者による記述で、独立検証していない。"
stars: 240
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2135194372488482901"]
fetched_at: "2026-12-22T10:29:59.013266+00:00"
---

# oppi

## 出来ること

- Pi 1.2.0の4つのツールとシステムプロンプトを拡張で置き換える。READMEでは、既定のBashタイムアウトを300秒にする設定、出力を先頭と末尾から残す切り詰め、進捗バーの整理、画像ファイル名の表示、編集後の変更行表示、引数名の別名受け入れなどを説明している。README記載の比較やテスト結果は作者による報告。

## 目的・背景

- READMEはHarness Leaderboardのtrajectoryで見つかった課題を変更理由として挙げ、Piのモデル、コンパクション、reasoning replay、セッション、JSON出力を維持しつつ、ツールとプロンプトを変更すると説明している。

## 依存関係

- README記載ではPi 1.2.0をlockfileからインストールする。Piパッケージとして使う場合、Pi本体が拡張のpeerDependenciesを提供する。

## 実行条件

- READMEには、lockfileからPiを導入して実行する手順と、既存のPiへの拡張読み込み方法がある。Bashタイムアウトは環境変数OPPI_BASH_TIMEOUTで秒数指定（既定300秒）、OPPI_MAX_OUTPUT_CHARSの既定値は12000、OPPI_OUTPUT_DIRの既定値は/tmp/oppi-output。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `cd lock && npm ci --ignore-scripts && cd ..` の後、`bin/oppi --print "fix the failing test"` を実行する。既存のPiで一時的に使う例は `pi -e git:github.com/huggingface/oppy`。

## 変更履歴

- 2026-12-22: 初回登録

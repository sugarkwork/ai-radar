---
name: "evo"
genre: "coding-agent"
url: "https://github.com/evo-hq/evo"
repo: "evo-hq/evo"
license: "Apache-2.0"
stars: 1541
language: "Python"
created: "2026-04-05"
updated: "2026-11-17"
forks: 121
open_issues: 37
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 16252
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・性能の説明は作者による記述で、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:11:48.812764+00:00"
---

# evo

## 出来ること

- 既存のコードベースで最適化対象と評価指標を設定し、ベンチマーク実行と変更を反復するエージェント用オーケストレーター。READMEによると、複数のサブエージェントを分離したgit worktreeで並列実行し、共有された失敗トレースや仮説を参照できる。ゲートに失敗した実験は破棄され、ダッシュボードで実験を確認できる。これらはREADMEに記載された機能であり、独立検証済みの結果ではない。

## 目的・背景

- READMEでは、単一ブランチで改善を積み上げるautoresearchの考え方に、探索木、並列エージェント、共有状態、回帰・安全性チェックのゲート、可観測性を加えるものと説明している。

## 依存関係

- CLIの導入には`uv`を使用し、利用するホストのCLIとevoプラグインを導入する。リモート実行バックエンドを使う場合はModal、E2B、Daytona、AWS、Azureなどに対応する追加パッケージを指定する。

## 実行条件

- README記載の対応ホストはClaude Code、Codex、Cursor、Kimi、OpenClaw、Hermes、Opencode、Pi。実験はローカルまたはリモートサンドボックスで実行できる。実験には対象リポジトリのベンチマークコマンドと指標が必要で、`discover`で設定する方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`uv tool install evo-hq-cli`でCLIを導入し、利用するホストCLIを用意したうえで`evo install <host>`を実行する。その後、ホスト上で`/evo:discover`を実行して最適化対象・ベンチマークコマンド・指標の方向を設定し、`/evo:optimize`でループを開始する。起動構文はホストごとに異なる。

## 変更履歴

- 2026-12-27: 初回登録

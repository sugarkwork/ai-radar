---
name: "Project Cornelius"
genre: "agent-framework"
url: "https://github.com/Abilityai/cornelius"
repo: "Abilityai/cornelius"
license: "MIT"
stars: 121
language: "Python"
created: "2025-11-02"
updated: "2026-11-25"
forks: 36
open_issues: 10
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 14
size_kb: 29218
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能や本番利用状況は配布者の説明で、独立検証はしていない。Trinity上での自律運用にはTrinityが必要。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RealMarvelX/status/2119936676961136776"]
fetched_at: "2026-11-26T07:21:03.549780+00:00"
---

# Project Cornelius

> 出典の確認日時: 2026-11-26 07:20 UTC ～ 2026-11-26 07:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Markdownノートを蓄積して関連を見つけ、知識の取り込み元と著者を記録し、結論が承認済み知識になる前に人間の明示的な承認を求める。検索・接続発見・定期的な調査や仮説検討などの機能を説明している。これらは配布者の説明であり、独立検証はしていない。

## 目的・背景

- 個人や組織の思考・経験を再利用可能な知識として蓄積し、モデルを再訓練せずに知識を積み上げることを目指すテンプレート。READMEでは、ローカルまたは自前のTrinityサーバー上でMarkdownファイルを使い、任意のモデルに対応すると説明している。

## 依存関係

- READMEはClaude CodeとObsidianを基盤として挙げている。自律運用はTrinity上で行う想定で、Trinityが定期実行、エージェント間委任、隔離コンテナ、監査ログ等を提供すると説明している。

## 実行条件

- READMEによると、単体ではClaude Code上で探索・開発に利用でき、自律運用はTrinity上での利用を想定。新規環境は空の知識ベースで開始し、任意で同梱のシードライブラリを追加できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の更新後手順は、`./run_index.sh` を実行し、その後 `/detect-tensions` を実行すること。初回セットアップでは `/first-run` を使い、シードライブラリを追加する場合は `/first-run --with-library` を指定する。

## 変更履歴

- 2026-12-05: 初回登録

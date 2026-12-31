---
name: "verification-skill-example"
genre: "coding-agent"
url: "https://github.com/poteto/verification-skill-example"
repo: "poteto/verification-skill-example"
license: "unknown"
stars: 469
language: "unknown"
created: "2026-07-30"
updated: "2026-07-30"
forks: 65
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "READMEは本プロジェクトを「 heavily fictionalized example」「Nothing here is a real product」と説明し、CLI本体のスクリプトは意図的に省略している。実製品での動作や検証効果は未確認。ライセンスはGitHub APIの取得値でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2137974681089282155"]
fetched_at: "2026-12-31T20:29:56.717044+00:00"
---

# verification-skill-example

## 出来ること

- 既存の大規模デスクトップアプリを想定し、機能ごとの短いマップとプロジェクト内スキルを使って、変更に関係するユーザー操作経路を検証する構成例。機能ファイルには、画面上の入口、ハーネスでの操作方法、典型的な不具合を記録する設計。READMEの手順例は、機能資料の選択、doctor実行、影響する成功・キャンセル・エラー・空状態・永続化経路の操作、証拠取得、広範囲の回帰確認。

## 目的・背景

- READMEは、エージェントが毎回大きなWiki全体を読み直すコストを避ける目的で、変更対象に絞った機能資料を開き、UI変更と同じPRで資料のずれを直す構成を説明している。サンプルは架空化されており、実製品の検証結果を示すものではない。

## 依存関係

- READMEには依存関係の一覧や必要な実行環境の記載がない。

## 実行条件

- READMEはスキルと機能マップの構成およびコマンド例を示すが、実行に必要なOS、ランタイム、依存関係の具体的条件は記載していない。CLI本体のドライバースクリプトは意図的に省略されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 変更に対応する機能ファイルを選ぶ。2. `doctor`でインスタンスが新しいことを確認する。3. 記載された到達可能な入口と、変更が影響し得る成功・キャンセル・エラー・空状態・永続化の経路を操作する。4. スクリーンショット、DOM assertion、クリップボード、ネットワーク、再読み込み後の往復確認などの証拠を取得する。広範囲の確認ではfeatures READMEの順に進め、最後に`multi-surface-journeys.md`を確認する。実行可能なCLI本体はこのサンプルに含まれない。

## 変更履歴

- 2026-12-31: 初回登録

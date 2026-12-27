---
name: "awesome-agent-motion-skills"
genre: "video-gen"
url: "https://github.com/charetterat/awesome-agent-motion-skills"
repo: "charetterat/awesome-agent-motion-skills"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは掲載スキルの導入構文・依存スタック・再現実行を確認済みと述べていますが、この候補のREADME以外でその確認結果は独立に検証していません。掲載数値や品質評価もREADME記載の情報として扱います。 GitHub APIでライセンスを確認できていません。"
stars: 8
forks: 1
open_issues: 2
size_kb: 46
language: "Python"
created: "2026-10-08"
updated: "2026-12-22"
archived: false
commits_30d: 7
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dking_ai/status/2132040533854081283"]
fetched_at: "2026-12-27T03:03:27.847614+00:00"
---

# awesome-agent-motion-skills

## 出来ること

- Claude Code、Codex、Cursorなどのコーディングエージェント向けに、動き・映像制作スキル7件を用途別に比較できます。READMEの一覧では、アート系アニメーション、UI遷移、製品紹介映像、連続カメラ演出、ナレーション付き解説映像、Lottieアニメーション、既存モーションの調整を扱っています。

## 目的・背景

- READMEは、作りたい成果物に合わせてスキルを選ぶための一覧として説明しています。各スキルの主な用途、レンダリング技術、出力形式、導入コマンド、前提条件や制約を掲載しています。

## 依存関係

- 依存条件はスキルごとに異なります。README記載では、video-shotcraftはRemotion環境とサーバー側フレーム描画用Chrome、video-talkcraftは音声ファイルまたはTTSプロバイダーのキーとRemotion CLIが前提です。transitions.devは対象プロジェクトにNode.js環境とFramer MotionまたはGSAPが必要とされています。他の項目にもブラウザー機能やLottieプレイヤーなどの条件が記載されています。

## 実行条件

- READMEは掲載スキルをClaude Code、Codex、Cursor向けとして紹介し、例として `npx skills add alchaincyf/huashu-art-motion`、`npx skills add Vincentwei1021/video-shotcraft` などの導入コマンドを示しています。実際の動作条件は選ぶスキルと対象プロジェクトに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの用途別一覧から作りたい成果物に合うスキルを選び、該当項目に記載された `npx skills add <作者>/<リポジトリ>` 形式のコマンドで導入します。導入前にその項目の技術スタック、前提条件、制約を確認してください。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Nightshift"
genre: "coding-agent"
url: "https://github.com/orwa-mahmoud/nightshift"
repo: "orwa-mahmoud/nightshift"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は単独アプリ・サービス不要と説明するが、READMEはプラグイン利用にもコアの導入を要求し、導入時にアプリを開くと説明する。導入後のアプリ常時起動は要求されていない。 READMEでは別途コアのインストールが必要。実行時間短縮は作者の報告であり、独立検証は未実施。"
stars: 372
forks: 47
open_issues: 14
size_kb: 27651
language: "Rust"
created: "2026-07-14"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2122541492380008471"]
fetched_at: "2026-12-22T13:26:38.174720+00:00"
---

# Nightshift

## 出来ること

- Claude Code、Codex、Cursor、Antigravity向けのプラグイン。計画中はプロジェクトコードを読み取り専用にし、合意した作業をチェックリスト化する。実行時の判断は理由とともに記録し、各項目の成果、却下した試み、チェック結果、時間、トークン使用量をレビューできる。独立した項目は別のworktreeで並列処理できる。

## 目的・背景

- 長時間のエージェント作業で判断待ちを減らし、後から成果を項目単位で確認するための仕組み。作者は31項目の並列実行例を掲載している。

## 依存関係

- 対応ホストとNightshiftのコアが必要。コアの導入にはNode 22.22以降を使用する。READMEによると専用APIキーは不要。

## 実行条件

- macOS、Linux、Windowsを対象とし、Gitリポジトリと通常のフォルダで利用可能とREADMEに記載。Codexではフックの確認と信頼設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでは `codex plugin marketplace add orwa-mahmoud/nightshift`、`codex plugin add nightshift@nightshift` を順に実行する。`/hooks` またはアプリのHooks設定で内容を確認して信頼する。`npx nightshift-agents@latest` でコアを導入する。アプリが開いたらプラグイン利用時は閉じてよい。対象プロジェクトでsetupスキルを選択して設定し、planスキルで計画を開始する。

## 変更履歴

- 2026-12-22: 初回登録

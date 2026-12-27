---
name: "agent-trace (agent-strace)"
genre: "coding-agent"
url: "https://github.com/Siddhant-K-code/agent-trace"
repo: "Siddhant-K-code/agent-trace"
license: "MIT"
stars: 313
language: "Python"
created: "2026-03-15"
updated: "2026-12-27"
forks: 62
open_issues: 41
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11529
archived: false
flags: ["unverified"]
risk_notes: "作者はExperimentalと明記し、独自の脅威モデル・対策・テストなしに本番環境のセキュリティ境界として扱わないよう注意している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2137124159792804116"]
fetched_at: "2026-12-27T12:45:50.050131+00:00"
---

# agent-trace (agent-strace)

## 出来ること

- コーディングエージェントのセッションをローカルファイルに記録し、記録を読み込んでPR向けのレビュー所見を作成する。`health`で記録された内容と取りこぼしを確認し、`cognitive-debt`でレビューなしにマージされたエージェント作成コードを追跡する。READMEはこれらの処理についてLLM不要と説明している。

## 目的・背景

- エージェントが作成したプルリクエストをマージする前に、セッション記録から何が確認でき、何が確認できないかをレビューするためのツール。

## 依存関係

- READMEのクイックスタートでは`uv tool install agent-strace`を案内している。README抜粋からは、依存パッケージの詳細は確認できない。

## 実行条件

- READMEでは、Codex、Copilot、Claude、Gemini、Cursor向けのセットアップ例を掲載し、フックを読み込ませるためエージェントの再起動を案内している。Codexではフックを設定画面または`/hooks`で確認して有効化する必要があると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv tool install agent-strace`で導入し、例として`agent-strace setup --cli copilot`で対象エージェントのフックを設定する。エージェントを再起動して作業後、`agent-strace replay`、`agent-strace health`、`agent-strace review`を実行する。Codex利用時はフックの確認・有効化も必要。

## 変更履歴

- 2026-12-27: 初回登録

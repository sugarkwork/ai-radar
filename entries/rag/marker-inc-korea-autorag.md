---
name: "AutoRAG"
genre: "rag"
url: "https://github.com/Marker-Inc-Korea/AutoRAG"
repo: "Marker-Inc-Korea/AutoRAG"
license: "Apache-2.0"
stars: 6085
language: "TypeScript"
created: "2024-01-10"
updated: "2026-12-26"
forks: 576
open_issues: 159
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 116308
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたベンチマーク結果と性能効果は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2132546216705593789"]
fetched_at: "2026-12-26T13:57:09.196098+00:00"
---

# AutoRAG

## 出来ること

- READMEでは、PDF、Office/HWP文書、音声・動画、メール、チャット、コーディングセッションなどをローカルで検索するRAGツールとして説明されている。単独利用のほか、Claude Code、OpenCode、Codex、Cursor、Gemini CLIなどやMCPクライアントへの接続を案内している。検索履歴を使ったランキング学習とQuery-LoRAによる適応方法も記載されている。

## 目的・背景

- READMEは、汎用の埋め込みモデルや固定ランキングでは利用者固有の文書・質問に適応しにくいという問題を挙げ、利用者の文書と検索傾向に合わせて検索を適応させることを目的として説明している。

## 依存関係

- READMEのQuick StartではNode.js 24以上またはBun 1.2以上を要件としている。Ollamaまたはllama.cppによるローカル実行、あるいは利用者自身のAPIキーを使う方法を記載している。個別機能の追加依存関係はこのREADME抜粋からは確認できない。

## 実行条件

- README記載の対象OSはmacOS、Linux、Windowsで、メモリ要件は8 GB以上。Docker不要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、利用するAIエージェントに示されたAutoRAG Lite MCPセットアップ手順を参照させ、インデックス対象フォルダを利用者に確認してからインデックスを作成し、検索で確認する流れを案内している。

## 変更履歴

- 2026-12-26: 初回登録

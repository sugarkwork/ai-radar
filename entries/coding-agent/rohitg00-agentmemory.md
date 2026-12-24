---
name: "AgentMemory"
genre: "coding-agent"
url: "https://github.com/rohitg00/agentmemory"
repo: "rohitg00/agentmemory"
license: "Apache-2.0"
stars: 31073
language: "TypeScript"
created: "2026-02-25"
updated: "2026-12-23"
forks: 2788
open_issues: 292
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 71467
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文ではAPI・ビューアーのURLが省略され、末尾も途中で切れているため、後半の手順や記載条件は確認できていない。検索品質の比較結果はREADME記載の報告であり、独立実測ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2133877181835055421"]
fetched_at: "2026-12-24T05:18:34.925407+00:00"
---

# AgentMemory

## 出来ること

- READMEでは、コーディングセッションを記録し、決定や修正を検索可能にして、後からエージェントが参照できると説明している。キーワード検索はAPIキーなしで利用でき、ローカルまたはリモートの埋め込みを使うと意味検索を追加できる。保存したメモリの閲覧・編集・書き出し・削除用のライブビューアーも案内されている。

## 目的・背景

- 複数のエージェントやツールをまたいでプロジェクト履歴、学び、セッション引き継ぎを利用するための、ローカル優先の永続メモリとして紹介されている。プロジェクト履歴を既定で手元に保存するとREADMEは説明している。

## 依存関係

- 導入要件としてNode.js 20以上、npm、npxが記載されている。macOS/Linuxの自動ランタイム設定にはcurl、POSIX sh、tarが必要。埋め込みプロバイダーなしではBM25検索を使用でき、ローカル意味検索を有効にする場合は初回の埋め込み要求時にXenova/all-MiniLM-L6-v2をダウンロードするとREADMEにある。

## 実行条件

- README記載の開始コマンドは `npx -y @agentmemory/agentmemory@latest`。WindowsではWSL2またはネイティブ設定手順が案内されている。メモリサーバーとビューアーは既定でloopbackにバインドするとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上などの要件を満たし、`npx -y @agentmemory/agentmemory@latest` を実行する。セットアップで利用するエージェントとプロバイダーまたはキー不要モードを選ぶ。ローカル意味検索を使う場合は `~/.agentmemory/.env` に `EMBEDDING_PROVIDER=local` を設定して再起動する。

## 変更履歴

- 2026-12-24: 初回登録

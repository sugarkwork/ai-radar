---
name: "MemPalace"
genre: "rag"
url: "https://github.com/MemPalace/mempalace"
repo: "MemPalace/mempalace"
license: "MIT"
stars: 60800
language: "Python"
created: "2026-04-05"
updated: "2026-12-01"
forks: 7685
open_issues: 830
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35477
archived: false
flags: ["unverified"]
risk_notes: "READMEはLongMemEvalでの「96.6% R@5 raw」を掲げているが、この値の評価条件と独立した再現結果はREADMEの記載だけでは確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120488963580338374"]
fetched_at: "2026-12-02T23:18:24.079309+00:00"
---

# MemPalace

## 出来ること

- 会話履歴を逐語的に保存し、意味検索で取り出す。人物・プロジェクトを「wings」、話題を「rooms」、原文を「drawers」とする構造で検索範囲を指定できる。READMEによれば、情報は利用者が明示的に選択しない限り端末外に送られない。MCPサーバー、CLI、Dockerイメージを利用でき、ChromaDBを既定として複数の保存バックエンドを選択できる。

## 目的・背景

- 会話履歴を要約・抽出・言い換えずに保持し、構造化されたインデックスと意味検索で再利用するためのローカル優先AIメモリとして説明されている。

## 依存関係

- 既定のChromaDBに加え、READMEはnumpy、grpcioなどをCLIの依存関係例として挙げる。埋め込みを必要とする最初の処理ではモデルをダウンロードし、既定のminilmは約80 MB、embeddinggemmaは約300 MBと記載。Docker利用ではデータ永続化用の/dataボリュームが案内されている。

## 実行条件

- CLIはuv tool install、pipx、または有効化した仮想環境内のpipで導入する方法が案内されている。DockerではCPU向けのマルチアーキテクチャイメージが案内され、GPU版は公開イメージがなく自前ビルドが必要で、x86_64のみ。AndroidのネイティブTermux導入は未対応とREADMEに記載され、Android ARM64ではDebian PRootコンテナを使う方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は `uv tool install mempalace` の後に `mempalace init ~/projects/myapp`。DockerでMCPサーバーを動かす例は `docker run -i --rm -v mempalace-data:/data ghcr.io/mempalace/mempalace`。Dockerの初回埋め込み処理はモデル取得のためネットワーク接続が必要とされる。

## 変更履歴

- 2026-12-04: 初回登録

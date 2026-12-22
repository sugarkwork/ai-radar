---
name: "nomore"
genre: "coding-agent"
url: "https://github.com/globalmpc/nomore"
repo: "globalmpc/nomore"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。英語・韓国語・インドネシア語向けにフィルターを調整したと作者は説明している。日本語での抽出精度は不明。"
stars: 109
forks: 3
open_issues: 4
size_kb: 2590
language: "TypeScript"
created: "2026-10-24"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122538023455719442"]
fetched_at: "2026-12-22T13:37:38.972374+00:00"
---

# nomore

## 出来ること

- セッション内で繰り返された指示をまとめ、既存ルールと照合する。選択した指示を CLAUDE.md または AGENTS.md に追加できる。プロジェクト単位の分析と、合計値のみの共有用サマリーにも対応すると README は説明している。

## 目的・背景

- セッションの切り替えやコンテキスト圧縮後も、繰り返し伝えた指示をルールファイルに残すためのツール。繰り返しが一時的な作業指示の場合もあるため、提案は利用者が確認する。

## 依存関係

- Node.js 20 以降。README に記載の起動方法は npm パッケージを利用する。

## 実行条件

- Claude Code または Codex のセッションデータをローカルに保持していること。設定ディレクトリは CLAUDE_CONFIG_DIR、CODEX_HOME で指定可能。Codex 版は中間ディレクトリの AGENTS.md や project_doc_max_bytes を考慮しない。

対応言語: 指示抽出フィルターは英語・韓国語・インドネシア語向けに調整。（出典: https://github.com/globalmpc/nomore）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code は `npx @globalmpc/nomore` で提案を確認し、`npx @globalmpc/nomore --apply` で一件ずつ承認・編集する。Codex は `npx @globalmpc/nomore --agent codex`、追加時は `npx @globalmpc/nomore --agent codex --apply` を使う。対象を現在のプロジェクトに限定する場合は `--project .` を指定する。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "OpenAI.fm"
genre: "tts-audio"
url: "https://github.com/openai/openai-fm"
repo: "openai/openai-fm"
stars: 2944
forks: 7942
open_issues: 6
size_kb: 1128
language: "TypeScript"
created: "2025-04-15"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 38
commits_90d: 38
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133679126569533502"]
fetched_at: "2026-12-25T01:28:50.310791+00:00"
---

# OpenAI.fm

## 出来ること

- 音声と話し方を選び、台本から音声を生成・再生・WAV形式で保存できる。Python、TypeScript、C#、Java、Go、Ruby、cURLのコード例も表示できる。

## 目的・背景

- OpenAI Realtime APIの音声を試し、生成設定をコード例として利用するためのNext.jsデモ。READMEによると会話型モデルは台本の語句を変更したり、台本内の指示に応答したりする場合がある。共有前に録音を確認し、AI生成音声であることを明示する。

## 依存関係

- Node.js 26.x、npm、Next.js、OpenAI Node SDK、wsを使用する。音声生成には対象モデルへアクセスできるOpenAI APIキーが必要。短縮共有リンクを使う場合はNeon互換のHTTP APIとPostgreSQL接続設定が必要。

## 実行条件

- 音声生成にはAPI利用料金が発生する。音声・台本・話し方の設定確認とコード閲覧は認証情報なしで可能。公開運用時は認証、レート制限、支出制御が推奨される。生成は最大60秒またはPCM 4 MBで停止する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、openai-fmに移動してnpm ciを実行する。音声生成時はOPENAI_API_KEYを環境変数または.env.localに設定する。npm run dev -- --hostname 127.0.0.1で起動し、ブラウザーで開く。

## 変更履歴

- 2026-12-25: 初回登録

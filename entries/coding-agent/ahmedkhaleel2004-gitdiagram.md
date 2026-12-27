---
name: "GitDiagram"
genre: "coding-agent"
url: "https://github.com/ahmedkhaleel2004/gitdiagram"
repo: "ahmedkhaleel2004/gitdiagram"
license: "MIT"
stars: 20736
language: "TypeScript"
created: "2024-12-15"
updated: "2026-12-26"
forks: 1569
open_issues: 66
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 75807
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。生成図の正確性は保証されず、依存関係の一部が省略されたり誤った接続が描かれたりする場合があるとREADMEに記載。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2131272883397857716"]
fetched_at: "2026-12-27T20:42:27.923999+00:00"
---

# GitDiagram

## 出来ること

- 公開・非公開のGitHubリポジトリから、主要部分と接続を示すインタラクティブな構成図、短い説明文を生成する。リポジトリによっては約1分のナレーション付き動画も利用できる。図のコンポーネントから関連ファイルやディレクトリへ移動でき、PNG出力やMermaidソースのコピーに対応。

## 目的・背景

- READMEでは、未知のコードベースを把握する最初の手がかり、新しい参加者向けのREADME図の下書き、コーディングエージェント向けの構造マップとしての利用を挙げている。

## 依存関係

- ローカル実行にはBun、Cloudflare R2、Redis互換のHTTPエンドポイント、OpenAIまたはOpenRouterのAPIキーが必要とREADMEに記載。動画機能を有効化する設定にはAnthropic APIキー、OpenAI APIキー、音声用のVertex認証情報などが挙げられている。

## 実行条件

- README記載のローカル手順は、リポジトリをcloneし、`bun install`、`.env.example`を`.env`へコピーして設定を入力した後、`bun run dev`を実行する。公開サービスはGitHubのリポジトリを対象とし、GitLab、Bitbucket、ローカル上のコードは対象外と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリのURLで`hub`を`diagram`に置き換えるか、`gitdiagram.com/owner/repo`を開く。図をREADMEへ掲載する場合はExportからCopy Mermaidを選び、READMEのMermaidコードブロックへ貼り付け、必要に応じて内容を整理・修正する。動画は図のURLに`/video`を追加して開ける。

## 変更履歴

- 2026-12-27: 初回登録

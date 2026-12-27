---
name: "Roqer"
genre: "coding-agent"
url: "https://github.com/S4US/Roqer"
repo: "S4US/Roqer"
license: "AGPL-3.0"
stars: 246
language: "TypeScript"
created: "2026-09-25"
updated: "2026-12-20"
forks: 36
open_issues: 5
commits_30d: 28
commit_cadence: "daily"
commits_90d: 100
size_kb: 14165
archived: false
flags: ["unverified"]
risk_notes: "READMEではmacOSは未テストとされている。モデル接続はChatGPT/Codex、Claude Code、Gemini Antigravity CLI、またはOpenAI/Anthropic互換エンドポイントが必要。各モデル提供元の料金・アカウント条件はこのREADMEでは特定されていない。READMEに記載された機能・効果は作者の説明であり、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131263962922529224"]
fetched_at: "2026-12-27T21:10:34.156507+00:00"
---

# Roqer

## 出来ること

- Roblox Studio内のインスタンス、プロパティ、スクリプトを読み書きし、ソロ/複数クライアントのプレイテスト、ログ確認、スクリーンショット取得、性能プロファイリングを行うとREADMEにある。任意のBlender連携で、Robloxのパーツでは作りにくい形状をモデリングし、プレビュー後にplaceへアップロードできるとも説明されている。画像モデル連携によるテクスチャやアイコン生成、R15アニメーション作成にも対応すると作者は記載。

## 目的・背景

- 作者は、ChatGPT、Claude、Geminiまたは互換エンドポイントを使い、会話形式でRoblox Studioの制作・スクリプト作成・プレイテストを支援するローカルAIエージェントとして紹介している。Roqerのアカウントやサーバーは不要で、会話はローカル保存され、モデル提供元へ直接送信されるとの説明。

## 依存関係

- README記載: Node.js 20以上、Roblox Studio（Windows）またはLinux上のVinegar、対応するモデル環境（ChatGPT＋Codex app、Claude＋Claude Code、Gemini＋Antigravity CLI、またはOpenAI/Anthropic互換エンドポイント）。

## 実行条件

- READMEのソースビルド手順: git clone https://github.com/S4US/Roqer.git、cd Roqer、npm install、npm run build:all、npm run start:desktop。起動時にRoqerがStudioプラグインをインストールし、Studioを開くか再起動してプラグインを読み込む。LinuxはVinegarを利用する。macOSは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. WindowsでRoblox Studio、またはLinuxでVinegarを準備し、Node.js 20以上と対応モデル環境を用意する。2. README記載のclone、npm install、build:all、start:desktopを順に実行する。3. Roblox Studioを開くか再起動し、placeを開いてRoqerでモデルを選択し、指示を入力する。

## 変更履歴

- 2026-12-27: 初回登録

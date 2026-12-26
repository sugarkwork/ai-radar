---
name: "Point & Click AI Template"
genre: "coding-agent"
url: "https://github.com/oldrooster/pnc-ai-template"
repo: "oldrooster/pnc-ai-template"
license: "unknown"
stars: 1
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 279
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknown。README記載の生成費用は作者による概算で、独立確認した価格ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132785244008820928"]
fetched_at: "2026-12-26T09:50:10.001606+00:00"
---

# Point & Click AI Template

## 出来ること

- ブラウザーで動くポイント＆クリック型アドベンチャーを制作するテンプレート。READMEでは、未作成のアートをプレースホルダー表示して最初の部屋からプレイ可能にする構成、アセット種別ごとに選べるAIプロバイダー、開発用スキル、歩行可能エリアやホットスポット等を編集するジオメトリエディターを説明しています。費用見積もり付きのリクエスト記録、予算超過時の確認、送信せず費用を表示するdry-runも記載されています。

## 目的・背景

- アートが揃う前からブラウザーアドベンチャーの開発とプレイを始められるようにするテンプレートです。READMEによると、同梱サンプルはこのスキルとツールで制作され、調整にも使われています。

## 依存関係

- README記載の基盤は Phaser 4、TypeScript、Vite。アセット生成には設定したプロバイダーを使い、Gemini、fal.ai、ElevenLabs、セルフホストのStable Audio 3サーバーを例示しています。

## 実行条件

- Node.js 20以上、ffmpeg、git-lfsが必要とREADMEに記載。利用するプロバイダーに応じてAPIキー等を設定します。READMEはClaude Codeでリポジトリを開き「start a new game」と依頼する開始方法を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: GitHubのテンプレート機能でコピーし、`npm install`を実行。`.env.example`を`.env`にコピーして使うキーを設定し、`npm run doctor`で不足項目を確認、`npm run dev`で起動します。新規ゲームはClaude Codeで開いて「start a new game」と依頼します。

## 変更履歴

- 2026-12-26: 初回登録

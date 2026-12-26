---
name: "cartoon-shorts-kit"
genre: "3d-motion"
url: "https://github.com/WinkLore/cartoon-shorts-kit"
repo: "WinkLore/cartoon-shorts-kit"
stars: 226
forks: 64
open_issues: 3
size_kb: 350
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132407756527194441"]
fetched_at: "2026-12-26T17:53:35.182651+00:00"
---

# cartoon-shorts-kit

## 出来ること

- Claudeを使った縦型アニメーション短編の制作手順とツール一式を提供する。three.jsで描画するペイント調の3D世界に、平面の2Dキャラクターを配置する構成。READMEでは、足を接地させる3D骨格、衣服の向き調整、照明に追従する顔の陰影、段階的な表情切り替え、単語タイミングに基づく口の動き、カメラと接触のチェック機能を説明している。Remotionで動画をレンダリングする。

## 目的・背景

- Claude Codeのスキルと作例を使い、脚本からセット、キャラクター、アニメーション、カメラ、レビュー、レンダリングまで短編制作を進めるためのキット。READMEには、帆船の甲板を舞台にした10秒の作例が記載されている。

## 依存関係

- Claude Codeと有料Claudeプラン、Node.js 18以上、インターネット接続が必要。音声機能と動画チェッカーにはPython 3.10以上とffmpegが必要で、Pythonパッケージとしてnumpy、scipy、pillowが記載されている。soundfileとfaster-whisperは任意。

## 実行条件

- 空きディスク容量約1 GB、RAM 8 GB以上が目安。READMEではWindows 11でテスト済み、macOSとLinuxは動作する見込みだが未テストとしている。GPUがあるとレンダリングが速くなる。GPU関連エラー時はRemotionの設定をCPU描画向けに変更する回避手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubからZIPを取得して展開し、フォルダー名を`cartoon-shorts-kit`に変更してClaudeのskillsフォルダーへ配置する。作業用コピーを作成して`npm install`、`npm run fetch-assets`、`npm run typecheck`、`npm run check`、`npm run still`を実行する。次に作業用フォルダーでClaude Codeを起動し、キットを使って短編を作るよう依頼する。READMEによると、アイデア、脚本、セットの静止画、最終動画の各段階で確認を求める。

## 変更履歴

- 2026-12-26: 初回登録

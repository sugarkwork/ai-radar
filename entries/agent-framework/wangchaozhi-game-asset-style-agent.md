---
name: "Game Asset Agent"
genre: "agent-framework"
url: "https://github.com/wangchaozhi/game-asset-style-agent"
repo: "wangchaozhi/game-asset-style-agent"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-10-15"
updated: "2026-12-25"
forks: 5
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 1619
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、デモモードの画像はオフラインのMock画像で、Claudeと画像モデルの接続後に実生成となる。生成機能の利用にはAnthropic APIキーと、対応する画像モデルのAPIキーまたはStable Diffusion WebUIの設定が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132883383462023583"]
fetched_at: "2026-12-26T07:52:16.083196+00:00"
---

# Game Asset Agent

## 出来ること

- 参考画像をもとに色板、技法、線、光影、視点、比率などを含むスタイルガイドを作成し、プロジェクト内のゲーム素材生成に利用する。READMEには、生成画像の一貫性レビュー、色板外の色・タイル接合部・フレームの揺れの検査、後処理による修正、承認済み素材を使った追加参照、HTML形式のスタイル説明書出力が記載されている。画像生成はOpenAI、Gemini Image、Stable Diffusion WebUI、またはオフラインMockに対応すると説明されている。

## 目的・背景

- READMEでは、参考画像から再利用可能なスタイルルールを抽出し、同じゲーム向けの素材をまとめて生成・確認するAI美術監督Webアプリとして紹介されている。説明されている機能はリポジトリ作者の記述に基づく。

## 依存関係

- READMEのクイックスタートは npm install を案内している。実生成では Anthropic APIキーに加え、OpenAI APIキー、Gemini APIキー、またはSD WebUI URLのいずれかを設定する。デモモードはAPIキーなしで起動でき、Claudeを呼び出さずローカルのMock画像を使う。

## 実行条件

- README記載の直接実行条件はNode.js 22以上。npm ci、npm run build、NODE_ENV=production npm run start:prodで本番起動する手順がある。Docker Composeによる起動手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、npm install、.env.exampleを.envへコピーしてAnthropic APIキーと利用する画像モデルの設定を記入し、npm startで起動する流れ。キーなしで画面を試す場合は AGENT_MODE=demo npm start を使う。

## 変更履歴

- 2026-12-26: 初回登録

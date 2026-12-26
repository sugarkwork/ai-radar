---
name: "social-media-agent"
genre: "agent-framework"
url: "https://github.com/lucasgrow/social-media-agent"
repo: "lucasgrow/social-media-agent"
license: "MIT"
stars: 12
language: "Python"
created: "2026-06-08"
updated: "2026-06-08"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2104
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能や効果は作者の説明で、独立した実機検証は未確認です。OpenAI/Gemini APIの利用料金や個別の利用条件はREADMEに記載がありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:56.337119+00:00"
---

# social-media-agent

## 出来ること

- READMEによると、プロフィールごとのInstagram投稿制作を支援します。Instagram、X/Twitter、YouTubeのリンクから参照を取り込み、プロフィールのDESIGN.mdやVOICE.mdを使ったプロンプト生成、OpenAIまたはGeminiによる画像生成、HTMLでの文字スライド描画、複数枚カルーセル出力、参照画像を使った人物・場所・物体のグラウンディング、過去投稿の監査と学習ループを備えると説明されています。

## 目的・背景

- Claude CodeまたはCodexを操作役として、プロフィール単位のInstagram投稿制作を行うためのツールキットとファイルベースのプロジェクトです。サーバー、データベース、フロントエンドはなく、状態はprofiles/<name>/以下に保存するとREADMEに記載されています。

## 依存関係

- README記載の要件はPython 3.11以上、ローカルCobaltインスタンス用のNode.jsとpnpm、ffmpeg、OpenAIおよび/またはGeminiのAPIキーです。

## 実行条件

- READMEでは、install.shが仮想環境を作成し、パッケージをインストール、.env.exampleを.envへコピーし、Claude CodeとCodex向けスキルを設定してローカルCobaltを用意すると説明されています。APIキーを.envに設定して利用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、ディレクトリへ移動して./install.shを実行することです。その後.envにOpenAIおよび必要に応じてGeminiのAPIキーを設定します。Claude Codeでは/social-media-agentを使うかリンクと投稿内容を伝え、Codexではリポジトリを開いて利用します。

## 変更履歴

- 2026-12-26: 初回登録

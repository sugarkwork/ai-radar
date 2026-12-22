---
name: "LivLiv Stage"
genre: "other"
url: "https://github.com/livliv-dev/stage"
repo: "livliv-dev/stage"
license: "Apache-2.0"
stars: 97
language: "TypeScript"
created: "2026-11-08"
updated: "2026-12-18"
forks: 14
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 41727
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/yeko_L/status/2122284306446082118"]
fetched_at: "2026-12-21T21:27:32.112685+00:00"
---

# LivLiv Stage

## 出来ること

- 公式READMEは、複数のAIキャラクターを同じステージに配置し、キャラクター同士・視聴者・利用者との会話、配信、録画を行う用途を説明しています。挙げられている機能には、最大30体の配置（ブラウザー版は15体）、Twitchチャット連携、OBS出力、カメラによるフェイストラッキング、ゲームパッド、Neuro SDK、Live2D・VRM・PNG形式のキャラクター利用などがあります。録画はMP4出力に対応すると説明されています。

## 目的・背景

- READMEは、キャラクター制作を誰もが楽しめるようにすることを掲げ、キャラクター制作ツール、プレイヤー、キャラクターが観客と出会えるステージを公開するプロジェクトとして紹介しています。

## 依存関係

- ソースから開発する場合はNode.js 22.18以降が必要です。ローカルモデルを使う手順ではOllamaまたはLM Studioを案内しています。

## 実行条件

- READMEはmacOS（Apple silicon・Intel）、Windows（x64）、Webでの利用を案内しています。Web版はインストール不要ですが機能が少ないと説明されています。AIサービスは自身のAPIキー、ローカルモデル、またはlivliv.aiアカウントで利用する選択肢が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Stageを開いて目的を選びます。
2. デモを試す場合は「Watch a demo first」を選びます。READMEでは無料で設定不要と案内されています。
3. 音声を使う場合は Settings → Connect で対応サービスのキーを登録するか、デスクトップアプリでVoiceboxを使います。
4. デスクトップアプリでローカルモデルを使う場合は、Ollamaをインストールして `ollama pull qwen3` を実行し、Settings → Connect → Text modelでOllamaとモデルを選んでSaveします。LM Studioはローカルサーバーを起動し、Otherを選んでサーバー情報とモデル名を入力する手順です。

## 変更履歴

- 2026-12-22: 初回登録

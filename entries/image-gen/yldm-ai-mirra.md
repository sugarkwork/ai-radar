---
name: "Mirra"
genre: "image-gen"
url: "https://github.com/yldm-ai/mirra"
repo: "yldm-ai/mirra"
license: "MIT"
stars: 110
language: "Go"
created: "2026-11-19"
updated: "2026-12-25"
forks: 21
open_issues: 26
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 80466
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、各プロバイダーAPIへのリクエストはフェイクを使ってテストされていますが、実サービスでの動作確認は全プロバイダーでは完了していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2123940632549011879"]
fetched_at: "2026-12-26T06:02:36.385807+00:00"
---

# Mirra

## 出来ること

- 顔、服、ポーズの参照画像を選び、画像モデルに人物画像を生成させるアプリです。任意で背景を選び、追加指示も指定できます。OpenAI、Google Gemini、Volcengine Ark、xAI、OpenRouter、EveryAPI、Alibaba Cloud Model Studio、Azure OpenAIのほか、stable-diffusion.cppやOpenAI互換サーバーに対応するとREADMEに記載されています。生成画像は保存後に作品一覧で管理できます。

## 目的・背景

- 参照ギャラリーから顔・服・ポーズを組み合わせて、指定した見た目の人物画像を生成するためのアプリです。READMEでは、ポーズと服の参照画像は実在人物を描写する用途などに使わないよう各ギャラリーの規約があると説明しています。

## 依存関係

- GoとNSGoを使います。画像生成には設定したプロバイダーの画像APIまたは対応するサーバーが必要です。

## 実行条件

- README記載のビルド要件はGo 1.27.4以降です。リポジトリのapps/mirraディレクトリでNSGoコマンドを実行します。macOSではiOS・Android向けビルドにも対応するとREADMEに記載されています。画像生成プロバイダーのAPIキーを設定し、接続テスト後に利用します。

対応言語: アプリのUI言語として英語、簡体字中国語、繁体字中国語、日本語、韓国語、スペイン語、フランス語、ドイツ語、ブラジルポルトガル語、ロシア語、イタリア語に対応するとREADMEに記載されています。（出典: https://github.com/yldm-ai/mirra）
日本語対応: アプリのUI言語として日本語に対応するとREADMEに記載されています。画像生成プロンプトの日本語対応はREADMEから確認できません。（出典: https://github.com/yldm-ai/mirra）

## 最短手順

- 1. `git clone https://github.com/yldm-ai/mirra`を実行します。2. `cd mirra/apps/mirra`へ移動します。3. `go tool nsgo dev`で開発実行します。4. アプリのMeまたはデスクトップ設定からプロバイダーとAPIキーを設定し、接続テストを行います。顔・服・ポーズを選んでGenerateを実行します。

## 変更履歴

- 2026-12-26: 初回登録

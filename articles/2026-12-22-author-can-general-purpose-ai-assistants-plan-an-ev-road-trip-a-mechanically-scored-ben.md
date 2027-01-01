---
name: "Can General-Purpose AI Assistants Plan an EV Road Trip? A mechanically scored benchmark of ChatGPT, Claude and Gemini against a charging-aware planner"
genre: "article"
url: "https://arxiv.org/abs/2612.37917"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "プレプリントの著者による評価結果であり、独立追試は確認していません。結果は論文記載のモデル・設定・旅行条件に基づきます。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138836456441249896"]
fetched_at: "2027-01-01T05:08:29.024753+00:00"
---

# Can General-Purpose AI Assistants Plan an EV Road Trip? A mechanically scored benchmark of ChatGPT, Claude and Gemini against a charging-aware planner

## テーマ

- ChatGPT、Claude、Geminiの一般向けWebアプリにEV旅行計画を作成させ、充電器の実在・車両との互換性、走行区間の実行可能性、基準プランとの差をスクリプトで採点するベンチマーク。論文はプロンプト、回答、採点スクリプト、判定データの公開も記載しています。

## 著者の主張

- 著者の報告では、5種類の旅行計画を各5回実施した計75回答・831区間のうち、重大な失敗がなかった回答はChatGPTが21/25、Claudeが23/25、Geminiが3/25でした。Geminiは高い推論設定で7/25、別モデルNeonの中設定で3/25だったとしています。著者は、利用可能な回答でも基準プランより所要時間が長くなる傾向を報告しています。これらは論文内の著者報告です。

## 裏取り・注意点

- arXiv掲載ページで著者、タイトル、投稿日と改訂日を確認しました。論文の要旨には、各プロンプトで開始充電率90%、到着時10%以上、1日最大10時間、ホテル充電なし等の共通条件を指定し、充電器を公開データで照合、EPA航続距離ルールと充電考慮型プランナーのエネルギーモデルで区間を評価したとあります。本文の結果はこの実験条件に限られ、実車での走行や独立機関による追試を示すものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Bryan Dixon, arXiv:2612.37917。公開日2026-12-22、現行ページは2026-12-24改訂のv2を表示。https://arxiv.org/abs/2612.37917

## 変更履歴

- 2027-01-01: 初回登録

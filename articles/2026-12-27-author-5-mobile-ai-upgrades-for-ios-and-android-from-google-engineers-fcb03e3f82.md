---
name: "5 mobile AI upgrades for iOS and Android (From Google engineers)"
genre: "article"
url: "https://www.youtube.com/watch?v=5wCuS-UCZ18"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "動画説明はAndroidとAppleのオンデバイスモデルを一つのSDKで扱うと紹介しているが、確認できたFirebase公式ハイブリッド推論手順はAppleアプリ向けで、Firebase AI Logic SDK v12.13.0以降かつApple Intelligence有効端末が条件。公式資料ではハイブリッド機能はExperimentalとされ、オンデバイス推論はテキスト生成に限定されるなどの制約がある。動画内の全機能・効果やAndroid側の具体的な対応範囲は独立確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137477688483061794"]
fetched_at: "2026-12-28T19:13:47.133680+00:00"
---

# 5 mobile AI upgrades for iOS and Android (From Google engineers)

## テーマ

- Google Cloud TechのモバイルAI開発に関する動画。Firebase AI Logicによるクラウド・端末内モデルの利用や、MCP、AGENTS.md、Agent Skillsを使ったコーディングエージェントの調整を紹介している。

## 著者の主張

- 動画説明では、Firebase AI Logicを通じて端末内モデルとクラウドモデルを用途に応じて使い分けられること、またコーディングエージェントにモバイル固有の知識を与える方法を取り上げている。これは動画側の説明であり、効果の独立実測を示すものではない。

## 裏取り・注意点

- Firebase公式資料にはAppleアプリでのハイブリッド推論手順があり、Firebaseプロジェクトとアプリを設定し、Firebase AI Logic SDK v12.13.0以降をSwift Package Managerで導入して、端末内モデルとクラウドモデルをHybridModelのprimary／secondaryに指定する例が掲載されている。端末内推論はApple Intelligence有効端末が必要で、公式資料上Experimental。オンデバイス推論には入力・機能の制限もある。動画説明にあるAndroidを含む一つのSDKという範囲や各コーディングエージェントの効果は、ここで確認した資料だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 動画: https://www.youtube.com/watch?v=5wCuS-UCZ18
Firebase公式ハイブリッド推論ガイド: https://firebase.google.com/docs/ai-logic/hybrid/ios/get-started

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Metrix.Bar Dashboards"
genre: "other"
url: "https://github.com/baranwang/metrix-bar"
repo: "baranwang/metrix-bar"
license: "unknown"
stars: 19
language: "unknown"
created: "2026-11-08"
updated: "2026-11-13"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 88
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく説明で、各ダッシュボードの実機動作や外部サービス接続は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119989928788414619"]
fetched_at: "2026-11-26T20:14:23.750922+00:00"
---

# Metrix.Bar Dashboards

> 出典の確認日時: 2026-11-26 20:13 UTC ～ 2026-11-26 20:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、Komariダッシュボードは複数サーバーの状態、リアルタイム帯域、通信量上限、負荷とpingの履歴を表示すると説明されています。TokensダッシュボードはAIコーディングのトークン使用量と日次支出、アカウント接続、3サイズのデスクトップウィジェット、共有可能な日次明細、複数デバイスからの投稿を掲げています。黄历ダッシュボードは中国の旧暦、日・時間ごとの暦、祭日、節気、月相アイコンを掲げています。これらはREADMEの説明であり、実機での動作確認ではありません。

## 目的・背景

- Metrix.Bar用のネイティブなメニューバー／システムトレイダッシュボードをまとめて提供するリポジトリです。各ダッシュボードはKomari、Tokens、黄历の用途に分かれています。

## 依存関係

- 利用にはMetrix.Barが必要です。KomariおよびTokensのダッシュボードは、それぞれのサービス（Komari、Tokens）向けとしてREADMEに記載されています。サービスとの接続条件や認証方式の詳細は、添付READMEだけでは確認できません。

## 実行条件

- Metrix.Barの設定画面からレジストリURLを追加する方法、または各`.bar`ファイルをURIスキームで直接インポートする方法がREADMEに記載されています。対応OSやMetrix.Barのバージョン条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Metrix.Barの「Settings → Registries」に `https://raw.githubusercontent.com/baranwang/metrix-bar/main/index.json` を追加します。READMEにはKomari、Tokens、黄历それぞれの`.bar`ファイルを直接インポートするURIも記載されています。

## 変更履歴

- 2026-12-05: 初回登録

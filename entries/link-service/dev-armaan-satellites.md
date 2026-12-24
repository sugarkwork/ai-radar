---
name: "Watched"
genre: "link-service"
url: "https://github.com/dev-Armaan/satellites"
repo: "dev-Armaan/satellites"
license: "MIT"
stars: 436
language: "TypeScript"
created: "2026-11-08"
updated: "2026-12-24"
forks: 62
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 81181
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135956633708847148"]
fetched_at: "2026-12-24T16:45:05.349010+00:00"
---

# Watched

## 出来ること

- 地点を指定し、過去7日間に上空を通過した衛星と公開画像を確認できます。衛星の通過を再生し、1980年代以降の画像によるタイムラプスを動画として保存できるとREADMEに記載されています。

## 目的・背景

- 衛星の通過と公開画像を地点に結びつけ、画像が公開されている通過、撮影範囲に入った可能性がある通過、単なる上空通過を区別して表示するサービスです。READMEは公開軌道のずれや画像公開の遅れなどの限界も説明しています。

## 依存関係

- README記載の技術構成はTypeScript、React 19、React Three Fiber経由のthree.js、zustand、Viteです。画像・軌道データ取得先としてPlanetary Computer、Element 84、NASA GIBS、CelesTrakなどが挙げられています。

## 実行条件

- 軌道検索と画像処理はブラウザー内のWeb Workersで動作し、サーバー側はCloudflare Workerの小規模な関数などで構成されるとREADMEにあります。サービス利用は無料・登録不要と記載されています。ローカル実行の具体的な条件は、提供されたREADME本文では確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の利用手順は、Watchedのサイトで地点を選び、過去7日間の衛星通過と公開画像を確認することです。タイムラプスは地点の画像を再生し、動画として保存できます。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Grand Theft GPU: San Silicon"
genre: "other"
url: "https://github.com/harpreetsahota204/GT-GPU"
repo: "harpreetsahota204/GT-GPU"
license: "unknown"
stars: 3
language: "JavaScript"
created: "2026-12-04"
updated: "2026-12-07"
forks: 4
open_issues: 22
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4956
archived: false
flags: ["unverified"]
risk_notes: "投稿文が述べる25 FPSの画面記録、キーボード・マウス操作、毎秒の構造化状態記録、および行動模倣等への利用は、添付READMEで確認できない。READMEには外部アセットの個別ライセンスを各自保持するとあるが、添付内容から個々の素材の利用条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2133340144019161433"]
fetched_at: "2026-12-25T18:35:35.944006+00:00"
---

# Grand Theft GPU: San Silicon

## 出来ること

- Three.jsとRapierによる三人称オープンワールド強盗ゲーム。徒歩で移動し、車や自転車、スクーターに乗り、街を探索できる。交通、群衆、警察の追跡、複数のミッション、昼夜サイクル、ラジオと位置連動音声を備える。READMEは、ワールド、運転、群衆、ミッション、警戒システム等が縦切り版で動作すると説明している。

## 目的・背景

- READMEでは、計算資源のない創業者がGPUを盗み、追跡をかわしてデモ日にたどり着く設定のパロディゲームとされる。投稿文はAI学習データ収集装置としての利用可能性を論じているが、添付READMEにそのデータ収集機能の記述はない。

## 依存関係

- ゲーム実行にはNode.js 22.12以降、または20.19以降が必要。アセットはGitリポジトリに含まれず、`npm run assets:fetch`でカタログに記録されたHugging Face上の固定版アセットを取得する。README記載の容量は約732 MB。

## 実行条件

- READMEのローカル起動手順は、リポジトリをcloneし、`npm ci`、`npm run assets:fetch`、`npm run dev`の順に実行する。アセット取得用に約1 GBの空きディスクが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.12以降（または20.19以降）を用意し、公式リポジトリをcloneする。リポジトリ内で`npm ci`、`npm run assets:fetch`、`npm run dev`を実行する。

## 変更履歴

- 2026-12-25: 初回登録

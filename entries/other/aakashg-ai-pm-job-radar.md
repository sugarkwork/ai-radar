---
name: "AI PM Job Radar"
genre: "other"
url: "https://github.com/aakashg/ai-pm-job-radar"
repo: "aakashg/ai-pm-job-radar"
license: "MIT"
stars: 3
language: "TypeScript"
created: "2026-09-28"
updated: "2026-11-24"
forks: 0
open_issues: 9
commits_30d: 30
commit_cadence: "daily"
commits_90d: 60
size_kb: 210
archived: false
flags: ["unverified"]
risk_notes: "READMEでは評価用の正解データセットと精度評価は今後の予定とされており、分類精度は確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/GitTrend0x/status/2125220584623640879"]
fetched_at: "2026-11-25T17:28:47.986539+00:00"
---

# AI PM Job Radar

> 出典の確認日時: 2026-11-25 17:28 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Greenhouse、Ashby、Leverの公開求人を取得し、タイトル、給与範囲、リモート勤務などの事実をコードで処理します。Jevの判定モデルをVercel AI Gateway経由で呼び出し、PM職かどうか、AIとの関連性、シニアリティ、MLやエンジニアリングの経歴要件などを分類します。求人は4グループに分ける設計です。

## 目的・背景

- タイトルの正規表現だけでは、Product Marketingなどの非PM職や、Application Performance Monitoringを指す「APM」を誤分類し得るため、コードによる事実抽出とモデルによる意味判定を組み合わせています。READMEはステータスを「in progress」とし、分類精度を測定済みとは主張していません。

## 依存関係

- Jevの判定モデルをVercel AI Gateway経由で利用します。AI Gatewayのキーが必要です。質問と判定閾値はpipeline/spec.jsonに置かれ、質問セットと求人ごとに回答をキャッシュするとREADMEに記載されています。

## 実行条件

- README記載の手順は、npm install後に.env.exampleを.envへコピーしてAI Gatewayキーを設定し、npm run fetch、npm run sample、npm run label、npm run snapshot、npm run devを実行するものです。GitHub Actionは毎朝求人を更新し、新規求人を分類します。各実行の上限は$0.25とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、npm installを実行し、.env.exampleを.envへコピーしてAI Gatewayキーを設定します。その後、npm run fetchで求人取得、npm run sampleでサンプル分類、npm run labelで全件分類、npm run snapshotでdata/radar.jsonを作成し、npm run devでローカルサイトを起動します。

## 変更履歴

- 2026-12-05: 初回登録

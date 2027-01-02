---
name: "JevFace"
genre: "3d-motion"
url: "https://github.com/yongzhouwangbowen/jev-face"
repo: "yongzhouwangbowen/jev-face"
license: "unknown"
stars: 0
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-07"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 31745
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できません。利用・再配布条件は不明です。作者の説明に基づく機能記述で、独立した実機検証は確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130293911742480675"]
fetched_at: "2027-01-02T02:04:03.828181+00:00"
---

# JevFace

## 出来ること

- READMEによると、テキストを変更するたびにJevが52個のARKit互換表情アクションと3軸の頭部動作を評価し、結果をパラメーター化された3D顔へ反映します。感情ラベルや手書きの感情プリセットを介さない設計です。逐字符/strict、最新優先/latest、回应文本/react、体现文本/mirror、惯性/embodied、原始/rawの各モードが記載されています。

## 目的・背景

- テキストに対するモデル媒介の感情フィードバックを、ブラウザー上の3D顔で表現する実験です。これはREADMEに記された作者の説明であり、効果の独立評価は確認していません。

## 依存関係

- README記載の実行要件はNode.js 20以上です。セットアップではnpm installを実行し、.env.localにTYPESAFE_API_KEYを設定します。

## 実行条件

- READMEの手順は、依存関係をインストールして.env.exampleから.env.localを作り、TYPESAFE_API_KEYを設定した後、npm run devを実行する流れです。JEV_MOCK=trueでモックモードを使えますが、READMEでは値は決定的なノイズで、感情判断ではないと説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20以上を用意する。
2. npm installを実行する。
3. .env.exampleを.env.localへコピーし、TYPESAFE_API_KEYを設定する。
4. npm run devを実行する。

キーを使わないUI開発ではJEV_MOCK=trueを設定できます。

## 変更履歴

- 2027-01-02: 初回登録

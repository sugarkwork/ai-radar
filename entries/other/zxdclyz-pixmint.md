---
name: "Pixmint"
genre: "other"
url: "https://github.com/zxdclyz/pixmint"
repo: "zxdclyz/pixmint"
license: "unknown"
stars: 21
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 21442
archived: false
flags: ["unverified"]
risk_notes: "READMEがQuick Startの途中までのため、ローカル実行やスプライト出力の具体的手順は確認できていない。READMEはMITNC-1.0を掲示している一方、GitHub APIのlicense値はunknown。利用条件はLICENSE本文を確認できていないため不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137730328144060436"]
fetched_at: "2027-01-01T06:08:23.807663+00:00"
---

# Pixmint

## 出来ること

- READMEによると、コードで定義した連続SDF形状をCPUでレンダリングし、2.5Dシーンや透過8方向スプライトシートとpivot JSONを生成できる。ピクセル密度を切り替えてもモデルを再コンパイルしない機能も掲げている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEは、ボクセルの積み重ね方式で曲面や影に生じる問題と、低解像度3Dフィルターでアンチエイリアスや色の制御が崩れる問題を挙げ、SDF/CSGを使ったピクセルアート生成手法を説明している。

## 依存関係

- READMEはランタイム依存関係ゼロと記載している。

## 実行条件

- READMEは純CPUで動作し、Nodeとブラウザーに対応すると記載している。ローカル実行の詳細な環境条件は、取得できたREADME範囲では確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはブラウザーのLive Playgroundを試す方法と、ローカル実行の冒頭として `npm install`、`npm test` が記載されている。続く手順は取得できたREADME範囲に含まれていない。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "H3 Character Sheet Designer"
genre: "image-gen"
url: "https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。READMEのGPU試験結果は作者報告。視点数や構図は参照画像・seedで変動する。ライセンスと詳細な依存バージョンは添付範囲では不明。 GitHub APIでライセンスを確認できていません。"
repo: "ukr8b3g-cmyk/H3-Character-Sheet-Designer"
stars: 721
forks: 96
open_issues: 11
size_kb: 4897
language: "Python"
created: "2026-10-03"
updated: "2026-12-06"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 61
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2121873004657582462"]
fetched_at: "2026-12-21T10:14:30.750963+00:00"
---

# H3 Character Sheet Designer

## 出来ること

- 主体画像1枚と任意の部位参照画像最大3枚を使用し、頭部6視点、全身3視点、衣服の前後、両手、両足・履物から最大13視点を選択できる。Expressionsでは正面の表情6種を3列2行で要求する。

## 目的・背景

- MiniMax H3の画像参照条件付けを使って設定画の配置と各視点の指示を組み立てる。Layout Imageで配置ガイドを使用できる。

## 依存関係

- ComfyUI向けのMiniMax H3 ImageおよびP-H3ワークフローが掲載されている。必要パッケージの詳細とバージョンは添付範囲では不明。

## 実行条件

- READMEにはComfyUI_WでのGPU試験が記載されている。必要VRAM、OSの対応範囲、モデルの取得条件は添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからMiniMax H3 ImageまたはP-H3 SubgraphのJSONを開く。主体画像を指定し、必要なら部位参照を追加する。視点と衣服設定を選び、必要に応じてUse Layout Imageを有効にする。表情集はExpressionsを有効にし、Promptsでカードを編集してApplyを選ぶ。

## 変更履歴

- 2026-12-22: 初回登録

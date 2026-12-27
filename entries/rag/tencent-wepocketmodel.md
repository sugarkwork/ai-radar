---
name: "WePocketModel (WePM)"
genre: "rag"
url: "https://github.com/Tencent/WePocketModel"
repo: "Tencent/WePocketModel"
license: "unknown"
stars: 1308
language: "Python"
created: "2026-11-16"
updated: "2026-12-25"
forks: 30
open_issues: 8
commits_30d: 84
commit_cadence: "daily"
commits_90d: 100
size_kb: 211251
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク順位・性能・メモリ比較は著者の報告で、独立検証は未確認。記載された約8 GBはBF16の重みメモリであり、KV cache、activation、framework overhead等を含む実行時メモリではない。入力の投稿抜粋にある埋め込み次元の選択肢やCPU条件は、提供されたREADME抜粋では確認できない。READMEにQuick Startへの案内はあるが、具体的な実行手順は提供された抜粋に含まれない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124941049206354104"]
fetched_at: "2026-12-27T16:57:07.049627+00:00"
---

# WePocketModel (WePM)

## 出来ること

- READMEは2B・4Bのマルチモーダルモデル系列として説明。機能は、画像・テキスト検索や候補順位付け向けのL2正規化埋め込み、OCR・画像キャプション・視覚質問応答・要約・応答生成、選択肢選択・順序尺度評価・二値判定。検索、生成、判断は共有バックボーンを用いる別機能として記載されている。

## 目的・背景

- 端末内アプリで検索・生成・判断ごとに別モデルを常駐させると、メモリやシステムの複雑さが増すという課題に対し、共有の視覚言語バックボーンで複数機能を扱う設計を掲げている。READMEの比較ではWePM-4BのBF16重みメモリを約8 GBと報告。比較値は重みのみで、KV cache、activation、framework overhead、runtime fragmentationを含まない。

## 依存関係

- 提供されたREADME抜粋では、実行に必要な依存パッケージやバージョンを確認できない。

## 実行条件

- READMEは2B・4BモデルのTransformers形式とGGUF形式の重みを案内し、WePM 1.0の2B・4BについてApple siliconでのMLX推論対応を記載している。具体的なOS・ハードウェア要件や必要メモリは、提供された抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはInference Quick Startを案内しているが、提供された抜粋に具体的なコマンドや設定手順がないため、ここでは再現手順を記載できない。

## 変更履歴

- 2026-12-27: 初回登録

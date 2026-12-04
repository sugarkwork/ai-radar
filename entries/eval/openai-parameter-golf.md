---
name: "OpenAI Model Craft Challenge: Parameter Golf"
genre: "eval"
url: "https://github.com/openai/parameter-golf"
repo: "openai/parameter-golf"
license: "MIT"
stars: 5203
language: "Python"
created: "2026-02-09"
updated: "2026-10-22"
forks: 3213
open_issues: 1412
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19167
archived: false
flags: ["unverified"]
risk_notes: "README記載のチャレンジ期間は3月18日から4月30日だが年の明記がない。READMEのリーダーボードには2026年5月1日までの結果が載る一方、測定情報では最終更新が2026-10-22で、現在の募集・提出受付状況は確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:57:03.784382+00:00"
---

# OpenAI Model Craft Challenge: Parameter Golf

## 出来ること

- 16MB以内のモデル成果物と8xH100で10分未満の学習という制約のもと、FineWeb検証セットのbits per byteで言語モデルを評価するチャレンジ。READMEは、パラメータ共有、低精度化や新しいトークナイザーなどの設計方向を例示し、参加者の提出とスコアを掲載している。

## 目的・背景

- READMEでは、パラメータ数を固定した条件で損失を最小化する課題として位置づけ、参加者が独自のモデル構造や圧縮手法を探ることを狙いとしている。リーダーボード提出の計算条件は参加コストを抑えるための制限と説明され、制限を満たさない提出向けのNon-record Submissionsにも言及している。

## 依存関係

- README抜粋から、学習コードの具体的な依存パッケージは確認できない。

## 実行条件

- リーダーボードへの提出条件として、8基のH100 GPUで学習を10分未満に終えること、モデル成果物が16MB以内であることが記載されている。これらはチャレンジの提出制約であり、一般的な動作要件の全容はREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の参加者フォームから自己紹介し、必要に応じてCompute Grantフォームから計算クレジットを申請する。フォームへの記入は参加必須ではない。具体的なコード取得・学習・提出手順は提示されたREADME抜粋では確認できない。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "Image Extender"
genre: "image-gen"
url: "https://github.com/boona13/image-extender"
repo: "boona13/image-extender"
license: "MIT"
stars: 1133
language: "TypeScript"
created: "2026-05-26"
updated: "2026-05-31"
forks: 140
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1198
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能や品質上の効果は作者による説明です。実用性・再現性は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131662840637341999"]
fetched_at: "2026-12-27T12:35:21.456109+00:00"
---

# Image Extender

## 出来ること

- 公式READMEによると、画像のアウトペイント、テキストからの画像生成、パララックス背景・オートタイル・スプライト・装飾用スプライトの生成に対応する5つの作業スペースがあります。パララックスはSky / Far / Mid / Nearのレイヤーを扱い、プレビューとZIP書き出しを備えると説明されています。タイルは13種類を1枚の4×4シートとして生成し、スプライトは体型プランとアニメーションを選んでキーフレームシートを作成する構成です。これらの説明はREADME記載の機能で、独立した動作確認はありません。

## 目的・背景

- 画像の拡張と2Dゲームアート生成を一つの小規模なWebアプリで扱うプロジェクトです。READMEでは、Google Geminiの画像モデルをOpenRouter経由で利用し、元画像と生成部分の境界をPoisson blendingで処理すると説明しています。

## 依存関係

- README記載ではGoogle Gemini画像モデルをOpenRouter経由で利用します。OpenRouter APIキーは利用者が用意する方式です。その他の依存関係は、提示されたREADME本文から確認できません。

## 実行条件

- READMEでは、OpenRouter APIキーをブラウザー内に保存して使う方式と説明しています。起動方法、必要な実行環境、OS、バージョン条件は、提示されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の操作概要：Extenderでは画像を読み込み、画像の端を選んでその方向へ拡張します。必要に応じてプロンプトやアートスタイルを指定し、候補から採用する画像を選びます。Parallax Studio、Tile Studio、Sprite Studio、Props Studioは上部の切替から選択します。APIキーの設定やアプリの起動手順は、提示されたREADME本文では確認できません。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "ComfyUI MiniMax-H3 / Seedance Prompt Enhancer T8"
genre: "prompt-design"
url: "https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8"
flags: ["unverified"]
risk_notes: "ライセンス条件は取得資料から確定できない。生成品質や成片での効果は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "T8mars/comfyui-minimax-h3-prompt-enhancer-T8"
stars: 455
forks: 43
open_issues: 3
size_kb: 864622
language: "Python"
created: "2026-08-03"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 12
commits_90d: 50
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:02:30.487396+00:00"
---

# ComfyUI MiniMax-H3 / Seedance Prompt Enhancer T8

## 出来ること

- 作者の説明では、ComfyUIでH3やSeedance向けのプロンプトを拡張する。H3 Image用の文生画像・参照画像編集、配色・撮影方法の設定、字幕参考入力などを提供する。

## 目的・背景

- 生成モデルの形式に合わせたプロンプト作成を支援する。READMEでは構造チェックと生成結果の品質評価を区別している。

## 依存関係

- ComfyUI上で使用する。API、ローカルGGUF、起動済みStrataなどの経路を利用できると作者は説明している。Strata橋接はサービスやモデルの起動・切替を行わない。

## 実行条件

- H3やSeedanceの追加設定は原則デフォルト無効。利用する経路によって外部サービスやモデルの準備が必要。追加のモデル訂正呼び出しには料金が発生する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIで対象のH3またはSeedanceノードを用意する。2. 配色を設定する場合は T8 Color Style Config を検索し、対応する任意入力へ接続する。3. 必要に応じて設定を有効にして生成する。READMEの visual_style_color_h3.json に接続例がある。

## 変更履歴

- 2026-12-22: 初回登録

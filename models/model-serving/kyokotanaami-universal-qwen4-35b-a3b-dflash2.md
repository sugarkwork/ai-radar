---
name: "Universal-Qwen4-35B-A3B-DFlash2"
genre: "model-serving"
url: "https://huggingface.co/KyokoTanaami/Universal-Qwen4-35B-A3B-DFlash2"
model: "KyokoTanaami/Universal-Qwen4-35B-A3B-DFlash2"
license: "apache-2.0"
downloads: 336
likes: 5
created: "2026-12-26"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "評価値と学習費用はモデル作者がモデルカードに記載した報告で、独立した再測定ではありません。RTX 3060以外のGPUでの速度向上は作者の予測であり、そのGPUでの実測結果ではありません。"
type: "model"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138147585680449634"]
fetched_at: "2026-12-30T15:35:23Z"
---

# Universal-Qwen4-35B-A3B-DFlash2

## 出来ること

- Qwen4-35B-A3B向けのspeculative decoding drafterモデル。モデルカードにはStage 1とStage 2の重み、学習手順、held-outデータを使った評価表、Strataおよび互換ローダー向けの利用例が掲載されています。

## 目的・背景

- 作者は、teacherの予測分布との一致と、先行トークンが受理された場合に後続予測へ進める性質を考慮して学習したと説明しています。Stage 1はキャッシュ済みteacher予測を使い、Stage 2はStage 1 drafter自身の提案をlive FP8 teacherで採点する方式です。

## 収録ファイル

- モデルカードはStage 1のmodel.safetensors、Stage 2のvariants/stage2_dreal_bf16.safetensors、Strata向けのstrata/stage1_bf16.packとstrata/stage2_dreal_bf16.packを案内しています。

## 実行条件

- モデルカードの案内では、Strata用packを使う方法と、config.jsonおよびmodel.safetensorsを読み込むDFlash2互換ローダーを使う方法があります。互換ローダー利用時の完全な依存関係や最低ハードウェア要件は、確認した記載からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Strataではstage1_bf16.packまたはstage2_dreal_bf16.packをdraft modelに指定し、例としてdraft=dflash2、draft-conf=0.45、draft-tap=block-input、draft-fallback=none、spec=8を設定します。BF16互換ローダーではリポジトリルートをStage 1として指定し、Stage 2では別フォルダーに重みを置いてmodel.safetensorsとして読み込む手順が記載されています。

## 変更履歴

- 2026-12-30: 初回登録

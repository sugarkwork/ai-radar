---
name: "Inkling 2 Mini Uncensored"
genre: "other"
url: "https://huggingface.co/OpenUncensored/Inkling-2-Mini-Uncensored"
model: "OpenUncensored/Inkling-2-Mini-Uncensored"
license: "apache-2.0"
downloads: 6172
likes: 241
created: "2026-11-20"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "拒否率・MMLU等の数値は作者が公開した小規模評価（32〜80件のプロンプト等）に基づく報告。作者自身も数件の差はノイズとして扱うよう記載し、長いエージェント作業やコーディングベンチマークは未測定としている。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2123966973172428928"]
fetched_at: "2026-12-26T08:04:15Z"
---

# Inkling 2 Mini Uncensored

## 出来ること

- 作者のモデルカードでは、Inkling 2 Miniを元に拒否方向のabliterationを施した、テキスト・画像入力対応の26Bパラメータモデル（有効パラメータ3.4B）と説明されている。チャットとthinking modeで利用でき、ローカル実行のほかOpenUncensored APIの利用例も掲載。

## 目的・背景

- 元モデルがループ型MoEで、中間12層を各トークンにつき3回通すため、一般的なabliteration手法では性能を損ないやすかったとして、作者は後半層の拒否方向を使い、注意出力だけを編集する手法を説明している。これは作者の説明であり、独立に再現・検証した結果ではない。

## 収録ファイル

- モデルカードには約20GBのチェックポイントと、編集方向・層ごとの強度を含む`edit.pt`の記載がある。作者によれば、128個の専門家層、視覚エンコーダ、DSpark speculatorは元モデルと同一で、注意出力射影20個を変更した。

## 実行条件

- 作者の記載では元チェックポイントと同様に実行し、SGLang、対応版のvLLM、またはInkling 2 Mini対応のTransformersを利用する。Transformersでは専門家層をBF16へ展開し約53GBになるとの説明がある。作者はSGLangをRTX PRO 6000、RTX 5090、DGX Spark、H200、GB300で確認したと報告。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにTransformersの`pipeline("image-text-to-text", model="OpenUncensored/Inkling-2-Mini-Uncensored")`例と、SGLangの起動例がある。例ではSGLangに`--enable-multimodal`、`--reasoning-parser inkling`、`--tool-call-parser inkling2`を指定する。実行例と手順はモデルカード記載に基づく。

## 変更履歴

- 2026-12-26: 初回登録

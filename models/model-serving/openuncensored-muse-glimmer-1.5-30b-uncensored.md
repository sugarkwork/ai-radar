---
name: "Muse Glimmer 1.5 30B Uncensored"
genre: "model-serving"
url: "https://huggingface.co/OpenUncensored/Muse-Glimmer-1.5-30B-Uncensored"
model: "OpenUncensored/Muse-Glimmer-1.5-30B-Uncensored"
license: "apache-2.0"
downloads: 3941
likes: 244
created: "2026-12-18"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "MMLUの結果は配布者が300問で実施したとする評価で、他の課題や長文処理での性能維持は確認できない。評価結果は独立に検証されていない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134159739017961509"]
fetched_at: "2026-12-22T11:43:01.807484+00:00"
---

# Muse Glimmer 1.5 30B Uncensored

## 出来ること

- 配布者の説明では、MetaのMuse Glimmer 1.5 30Bをベースに拒否応答を減らす改変を加えたモデル。モデルカードには画像を含む入力例と、vLLMを使ったサーバー起動手順が掲載されている。配布者の評価では、MMLU 300問のスコアはベースモデルと改変版の双方が87.7%。これは配布者による報告であり、独立検証済みの性能を示すものではない。

## 目的・背景

- 配布者は、拒否応答を生む方向を特定し、層0〜51のattention出力とMLP出力の重みに射影除去を適用したと説明している。配布者の評価条件と結果はモデルカードに記載されている。

## 収録ファイル

- モデルカードにはSafetensors、BF16、30B parametersと記載。改変方向などを収録したabliteration_edit.safetensorsについても説明がある。

## 実行条件

- モデルカードの手順ではvLLMを使用し、reasoning-parserおよびtool-call-parserにmuse_glimmerを指定する。必要なGPUメモリなどの具体的な最低要件はモデルカードに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の例: `vllm serve OpenUncensored/Muse-Glimmer-1.5-30B-Uncensored --generation-config auto --reasoning-parser muse_glimmer --tool-call-parser muse_glimmer --enable-auto-tool-choice --speculative-config '{"method":"dflash","model":"meta-models/Muse-Glimmer-1.5-30B-assistant","num_speculative_tokens":15}'`。リクエストごとにreasoning_effort（low、medium、high、xhigh）を送る方法も案内されている。

## 変更履歴

- 2026-12-22: 初回登録

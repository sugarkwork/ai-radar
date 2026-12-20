---
name: "Muse Glimmer 1.5 30B refusal direction"
genre: "model-serving"
url: "https://huggingface.co/alesha-pro/Muse-Glimmer-1.5-30B-refusal-direction"
model: "alesha-pro/Muse-Glimmer-1.5-30B-refusal-direction"
license: "apache-2.0"
downloads: 32
likes: 50
created: "2026-12-19"
updated: "2026-12-19"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/xiangxiang103/status/2134266024900051016"]
fetched_at: "2026-12-20T03:17:02Z"
---

# Muse Glimmer 1.5 30B refusal direction

## 出来ること

- 配布者の説明では、Muse Glimmer 1.5 30Bの実行時にllama.cppから制御ベクトルを適用し、モデル重みを変更せずに残差ストリームから拒否方向を射影除去する。強度や適用レイヤー範囲を指定できる。

## 目的・背景

- 配布者は、拒否応答を抑える方向をモデルの実行時に適用する目的で公開している。ベクトルはMuse Glimmer 1.5 30B INT4 GGUF Q4_Kを使って適合させたと記載されており、別量子化での挙動は未確認。

## 収録ファイル

- `Muse-Glimmer-1.5-30B-refusal-direction.gguf`（controlvector形式、F32の`direction.1`〜`direction.51`、hidden size 6656、1,360,256 bytes）。

## 実行条件

- 配布ページの記載では、`--cvec-mode project`とMuse Glimmer 1.5／DFlash-2に対応するllama.cppビルドが必要（master + PR #35154）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ掲載例：`llama-server -m Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --model-draft dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --spec-type draft-dflash --spec-draft-n-max 15 -ngld 999 -ngl 999 -fa on -c 16384 --control-vector-scaled Muse-Glimmer-1.5-30B-refusal-direction.gguf:1.0 --cvec-mode project --control-vector-layer-range 1 51`。配布者の説明ではscale 1.0は方向の全量射影。実行例の結果は独立検証していない。

## 変更履歴

- 2026-12-20: 初回登録

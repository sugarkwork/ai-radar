---
name: "VLoop-8B-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/VLoop-8B-GGUF"
model: "mradermacher/VLoop-8B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "対象のGGUF配布ページには、公式実装のVLoopループ推論をこのGGUFで実行できることの説明が見当たらない。公式READMEはVLoopPipelineを使うよう案内し、Transformersだけではループ・潜在スロット・停止ゲートが動作しないと明記している。このGGUF配布物でのループ推論対応と実用性は未確認。"
downloads: 2529
likes: 0
created: "2026-12-09"
updated: "2026-12-09"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2130789586813288538"]
fetched_at: "2026-12-28T07:47:19Z"
---

# VLoop-8B-GGUF

## 出来ること

- 動画と質問を入力し、動画内容について回答するモデルのGGUF量子化版。VLoop本体は動画を一度エンコードし、質問状態と少数の潜在スロットを動画のキャッシュに対して反復処理する方式。公式実装では停止ゲートが追加ループ数を0〜2回から選ぶ。

## 目的・背景

- 長い文章の思考過程を生成する代わりに、モデル内部の状態を反復更新して動画理解の推論を深める研究。公式資料は、追加ループ1回あたり推論FLOPsが1.2%増えると説明している。

## 収録ファイル

- 配布ページには複数のGGUF量子化ファイルと、マルチモーダル補助ファイルmmproj-Q8_0、mmproj-f16が掲載されている。配布ページ記載のQ4_K_Mは約5.1 GB。

## 実行条件

- 公式VLoop実装はPyTorch 2.4以降、Transformers 4.54〜4.57を要求し、H100でテストしたとREADMEに記載。16フレーム・bf16でのGPUメモリ目安はVLoop-8Bで24 GB。これらは公式実装の条件であり、対象GGUFで同じループ推論が動くことは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象の配布ページはllama.cppでの起動例として `llama serve -hf mradermacher/VLoop-8B-GGUF:Q4_K_M` と `llama cli -hf mradermacher/VLoop-8B-GGUF:Q4_K_M` を案内している。公式のVLoopループ推論手順は別途 `vloop` パッケージの `VLoopPipeline` を使うもので、GGUFとの接続手順は配布ページ・公式READMEから確認できなかった。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Looped-Qwen4-35B-A3B v2.2"
genre: "model-serving"
url: "https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B"
model: "sliderforthewin/Looped-Qwen4-35B-A3B"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿にあるDMTPモデル、600MB、推論速度2.5倍という説明はこの対象モデルの情報ではない。対象モデルカードではv2.2の通常設定におけるstock xhighとの総合精度は統計的に同等と報告され、初期v1.0の単一seedでの大幅向上は分散と出力上限の影響だったと訂正されている。カード掲載の評価値・実行例は作者側の報告であり、この審査では独立に再現していない。"
downloads: 0
likes: 575
created: "2026-12-05"
updated: "2026-12-07"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2129501679947239709"]
fetched_at: "2026-12-15T07:47:37.078275+00:00"
---

# Looped-Qwen4-35B-A3B v2.2

## 出来ること

- Qwen4-35B-A3Bの中間層を複数回通すためのloop adapter。モデルカードによると、v2.2は12.8Mパラメータで、ベースモデルの重みを凍結したまま利用する。Apple Silicon向けMLX、Sushi、vLLM/Strata向けなど複数形式が掲載されている。

## 目的・背景

- ベースモデルの重みを複製・更新せず、pass間の状態を再利用して推論時の再帰深度を増やす構成。作者の管理評価では、通常のstock xhigh設定に対する総合精度は統計的に同等と報告されている。作者自身が初期v1.0の大幅向上について、単一サンプルのばらつきと出力上限の影響だったと訂正している。

## 収録ファイル

- モデルカード記載の主なファイルは、ckpt_best.safetensorsとJSON設定、MLX向けmlx/default_t2・mlx/default_t3、Sushi向けsushi/default_t2・sushi/default_t3・loop/、vLLM/Strata向けckpt_best_alesha_v3.safetensorsとJSON設定。評価出力eval_v22も掲載されている。ファイル形式と対応ランタイムは版ごとに異なるため、利用するランタイムに合うものを選ぶ。

## 実行条件

- ベースモデルQwen/Qwen4-35B-A3Bが別途必要。モデルカードはApple SiliconのMLX系、Sushi、NVIDIA Hopper上のvLLM、Strataなどを挙げている。必要メモリや実行可否はベースモデル形式、量子化、ランタイム、選択するadapter形式に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの案内では、まず `pip install huggingface_hub[hf_xet]` を実行し、`hf download sliderforthewin/Looped-Qwen4-35B-A3B --local-dir Looped-Qwen4-35B-A3B` で取得する。次に利用ランタイムに対応するファイルを選ぶ。カードはMLX向けの配布物を示し、作者の技術資料はloop回数Tを1〜8で選べる形式や、Sushiでの `--loop <dir>` 指定などを説明している。細かな起動コマンドはランタイムと配布形式に従う。

## 変更履歴

- 2026-12-15: 初回登録

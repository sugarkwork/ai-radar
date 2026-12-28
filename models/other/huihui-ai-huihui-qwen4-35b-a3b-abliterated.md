---
name: "Huihui-Qwen4-35B-A3B-abliterated"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated"
model: "huihui-ai/Huihui-Qwen4-35B-A3B-abliterated"
license: "apache-2.0"
downloads: 9210
likes: 259
created: "2026-12-09"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "作者は拒否応答の低減を目的・効果として説明しているが、独立した評価結果は確認できていない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/support_huihui/status/2131013793241288956"]
fetched_at: "2026-12-28T01:01:24.692064+00:00"
---

# Huihui-Qwen4-35B-A3B-abliterated

## 出来ること

- Qwen/Qwen4-35B-A3Bをベースに、作者がabliterationによる拒否応答の低減を目的として作成したモデル。作者によると、公開モデル本体では0-indexedのレイヤー3〜31を処理している。Transformersなどでモデルを利用する例がモデルカードに掲載されている。

## 目的・背景

- 作者は、TransformerLensを使わずにLLMの拒否応答を取り除くための粗いproof-of-concept実装と説明している。独立した性能・安全性評価は確認できていない。

## 収録ファイル

- モデル重み・設定類のほか、`abliterated-patch-all` にパッチ用Safetensors 2点、適用スクリプト、READMEがある。パッチ用ディレクトリは直接ロードして実行するモデルではない。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLangでの利用例がある。必要なハードウェア、VRAM、各ライブラリの対応バージョンは明示されていない。パッチREADMEはWindows環境向け手順として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- パッチ適用手順（作者のREADME記載）：1) `hf download Qwen/Qwen4-35B-A3B --local-dir ./Qwen/Qwen4-35B-A3B` でベースモデルを取得。2) 対象リポジトリから `abliterated-patch-all/*` を取得。3) `patch-Qwen4-35B-A3B-safetensors-dec.py` を `--input-path ./Qwen/Qwen4-35B-A3B --patch-dir ./abliterated-patch-all --output-path ./huihui-ai/Huihui-Qwen4-35B-A3B-abliterated --start-layer 3 --end-layer 31` の引数で実行する。READMEは開始・終了レイヤーを0〜39の範囲で変更できると説明している。手順の再現や出力の動作は独立確認していない。

## 変更履歴

- 2026-12-28: 初回登録

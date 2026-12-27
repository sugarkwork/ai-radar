---
name: "AlphaAnything"
genre: "image-gen"
url: "https://huggingface.co/WLuLi/AlphaAnything"
model: "WLuLi/AlphaAnything"
license: "other"
flags: ["unverified"]
risk_notes: "FLUX系アダプターは非商用ライセンス、Qwen系はApache-2.0。別途読み込むベースモデルにも各モデルの利用条件が適用される。READMEでは4-step版の推論は通常うまく動く一方、Base版より不安定な場合があると説明されている。実用性・再現性は独立確認していない。"
downloads: 401
likes: 31
created: "2026-11-21"
updated: "2026-11-24"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_akhaliq/status/2124797213272690972"]
fetched_at: "2026-12-27T11:06:03Z"
---

# AlphaAnything

## 出来ること

- 配布ページには、FLUX.2 Klein 9B用のテキストからRGBA生成・画像からRGBA抽出アダプターと、Qwen-Image-2512用のテキスト生成・Qwen-Image-Edit-2511用の画像抽出アダプターが掲載されている。画像抽出では前景または背景レイヤーを指定できるとREADMEに記載。

## 目的・背景

- 論文は、事前学習済みRGB生成器を元の潜在空間のままRGBA生成へ拡張する手法を説明している。生成TransformerにLoRAを加え、凍結したRGB VAEデコーダーにアルファ用ブランチを付ける構成で、RGBA再構成の事前学習を行わないとしている。これらは論文著者の説明・評価であり、独立実測ではない。

## 収録ファイル

- 各チェックポイントディレクトリにadapter_config.json、pytorch_lora_weights.safetensors、alpha_decoder.safetensors、およびモデル別LICENSEを収録。アダプターにベースモデル本体は含まれず、Diffusers経由で別途読み込む。

## 実行条件

- 公式READMEはリポジトリのrequirements.txtによる依存導入と、チェックポイントのダウンロードを案内。推論例はPythonスクリプトで実行し、FLUX.2 Klein Base 9B、4-step版、Qwen-Image-2512、Qwen-Image-Edit-2511に対応すると記載。必要なGPU・メモリなどの具体的な最低要件は確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、公式リポジトリを取得して依存関係を導入し、Hugging Face CLIでチェックポイントを保存した後、scripts/flux2_klein/infer_t2rgba.pyなどを実行する。テキスト生成では--prompt、画像抽出では--imageと--descriptionを指定し、--output-dirに出力先を渡す。

## 変更履歴

- 2026-12-27: 初回登録

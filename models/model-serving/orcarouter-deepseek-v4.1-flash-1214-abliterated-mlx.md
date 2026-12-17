---
name: "DeepSeek-V4.1-Flash-1214-abliterated MLX"
genre: "model-serving"
url: "https://huggingface.co/orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-MLX"
license: "mit"
flags: ["malicious", "unverified"]
risk_notes: "モデルカードは、安全性調整を大幅に低減し、有害・違法な依頼にも応答し得ると説明している（https://huggingface.co/orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-MLX）。 モデルカードによると、Apple Siliconでのピークメモリ・生成速度は未測定で、このMLX版の出力品質、拒否率、画像入力も評価されていない。カード記載のベンチマーク値は量子化前のチェックポイントの結果。2-bit版は品質より搭載可能性を優先した構成で、劣化や出力のループがあり得る。安全性調整を大幅に低減した研究用途向けモデルであり、有害な依頼に応じるリスクがある。"
model: "orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-MLX"
downloads: 0
likes: 11
created: "2026-12-15"
updated: "2026-12-15"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/OrcaCyberHQ/status/2133098286160445839"]
fetched_at: "2026-12-17T03:06:36.844711+00:00"
---

# DeepSeek-V4.1-Flash-1214-abliterated MLX

## 出来ること

- 配布元は、DeepSeek-V4.1-Flash-1214を拒否方向の除去処理後に量子化したMLX版として公開している。2-bit、3-bit、4-bitの各版があり、テキスト生成と画像入力を扱う構成として説明されている。配布元は安全性調整が大幅に低減されているとも説明している。

## 目的・背景

- 配布元は、Apple Silicon上で利用するためのMLXビルドと説明している。用途として挙げているのは、AI安全性・解釈可能性研究、拒否機構の研究、レッドチーム、ガードレールや堅牢性の評価、管理された実験。一般利用者向けや本番環境への導入は、独自の安全対策なしでは対象外としている。

## 収録ファイル

- 各量子化用フォルダーに、量子化済み重み（safetensors）、mlx-vlm設定、テンソルごとの量子化設定、重みの往復誤差統計、トークナイザー、MITライセンス、SHA-256一覧を含むとモデルカードに記載。サイズは4-bitが458.7 GB、3-bitが364.3 GB、2-bitが212.2 GB。カード記載のメモリ目安は順に512 GB、512 GB、256 GBで、これはファイルサイズに基づき、ピークメモリは未測定。

## 実行条件

- Apple Siliconと、DeepSeek V4.1対応を加えたmlx-vlm forkが必要。配布元は通常版mlx-vlmのmainlineには対応実装がないと説明している。4-bit版の例では、forkをpipで導入し、Hugging Face CLIで4bitフォルダーを取得した後、mlx_vlm generateでテキストまたは画像入力を実行する。Apple SiliconではMetalバックエンドが自動使用されるとの記載がある。実行・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順例：`pip install git+https://github.com/Lazarus-931/mlx-vlm@wip/deepseek-v41-support`で対応forkを導入し、`hf download orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-MLX --include "4bit/*" --local-dir ./DeepSeek-V4.1-Flash-1214-abliterated-MLX`で4-bit版を取得する。テキスト生成は`python -m mlx_vlm generate --model ./DeepSeek-V4.1-Flash-1214-abliterated-MLX/4bit --prompt "Explain how a MoE router works." --max-tokens 256`。画像入力例は同じコマンドに`--image path/to/image.png`を加え、画像説明のpromptを指定する。これらは配布元の掲載手順であり、実機での動作は未確認。

## 変更履歴

- 2026-12-17: 初回登録

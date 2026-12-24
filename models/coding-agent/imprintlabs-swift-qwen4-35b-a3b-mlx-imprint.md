---
name: "Swift-Qwen4-35B-A3B-MLX-Imprint"
genre: "coding-agent"
url: "https://huggingface.co/imprintlabs/Swift-Qwen4-35B-A3B-MLX-Imprint"
model: "imprintlabs/Swift-Qwen4-35B-A3B-MLX-Imprint"
license: "apache-2.0"
downloads: 2154
likes: 12
created: "2026-12-13"
updated: "2026-12-13"
flags: ["unverified"]
risk_notes: "日本語の入出力対応はモデルカードで明記を確認できず不明。速度・品質・コンテキスト長の数値は配布者による特定環境での測定値で、他環境での再現性は未確認。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133833061431128152"]
fetched_at: "2026-12-24T18:44:33+00:00"
---

# Swift-Qwen4-35B-A3B-MLX-Imprint

## 出来ること

- Qwen4-35B-A3Bを基にしたMLX形式のローカル推論用モデル。モデルカードにはテキスト生成と画像入力の利用例があり、Splashを使う構成では画像入力を有効にできると配布者が説明している。コーディング、推論などの性能値も掲載されているが、いずれも配布者の測定報告。

## 目的・背景

- 配布者は、32 GBのApple Silicon Macで長いコンテキストを扱えるよう、Swift attention deltaを適用した混合精度の量子化モデルとして作成したと説明している。モデルカードの測定表では、32 GB M4 MacBook Air上のSplash 1.8.0と指定ドラフトモデルを使った比較を掲載。

## 収録ファイル

- Hugging Face上にMLXモデルファイルを分割して配布。カード記載のモデルサイズは27.0 GB（25.1 GiB）、11 shards。生成レシピとしてrecipe/splice_mlx_mixed.pyとrecipe/README.mdへのリンクもある。

## 実行条件

- 配布者が示すQuick StartはStock Splash 1.8.0以降を使用。モデルカードによるとSplash 1.8.0はmacOS 26.4以降のApple Silicon M3以降が必要で、M1/M2は非対応。MLX系の別エンジンについては必要機能の対応状況に条件が記されている。32 GB Macでの性能値は配布者の測定環境に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の例では、`splash serve --model imprintlabs/Swift-Qwen4-35B-A3B-MLX-Imprint --draft-model incoai/Qwen4-35B-A3B-DFlash2 --max-context 512K --max-concurrent-requests 4 --state-format bf16 --cached-states exact --max-cache-disk 8G --cache-history-spacing 4K --persistent-cache --language-only` を実行する。画像入力を使う場合は`--language-only`を外すと説明されている。READMEにはmlx-vlm経由の利用例や、MLXサーバーをPi等のクライアントへ接続する例も掲載。

## 変更履歴

- 2026-12-24: 初回登録

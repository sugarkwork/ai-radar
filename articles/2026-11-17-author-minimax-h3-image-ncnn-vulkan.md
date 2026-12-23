---
name: "MiniMax H3 Imageをncnn-vulkanで実行する手順と仕様"
genre: "article"
url: "https://make-profit.net/2026/11/17/genai-lab-103-h3image-ncnn-vulkan-minimax-h3-image-without-cuda-pytorch-python-single-executable-amd-radeon-rx-9060-xt-4-57s-per-step-intel-mac-cpu-10-reference-images-94gb-weights-vram-1gb-streaming/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "記事の著者は実機で動作確認していないと記載。速度値はREADME由来の作者計測であり、この記事で独立に再現・検証された結果ではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Phantom_202601/status/2122682055209504873"]
fetched_at: "2026-12-23T01:43:13.937461+00:00"
---

# MiniMax H3 Imageをncnn-vulkanで実行する手順と仕様

## テーマ

- MiniMax H3 ImageをCUDA・PyTorch・Pythonなしで実行するncnn-vulkan実装について、記事が紹介する仕様、実行オプション、作者の計測をまとめる。

## 著者の主張

- 記事によると、h3image-ncnn-vulkanはVulkan対応GPUまたはCPUで動作する単体実行ファイルで、テキストからの画像生成、画像編集、最大10枚の参照画像、バッチ生成に対応する。記事には`-p`でプロンプト、`-o`で出力先、`-i`で入力画像、`-s`で出力サイズ、`-l`でステップ数、`-g -1`でCPUを指定する例がある。既定のステップ数は6で、CPU実行にはBF16 Gemm対応のncnnビルドが必要とされる。重みはBF16のまま約93.5GBで、RAM・VRAM予算に応じた常駐とディスクストリーミングを行う設計だと説明している。作者計測として、1024×1024のDiT 1ステップがRX 9060 XTで4.57秒、RTX 3060で10.03秒と掲載されている。これらは記事がREADMEに帰属させている数値で、記事著者自身の実測ではない。

## 裏取り・注意点

- 記事は2026-11-13公開、11-17更新のリポジトリ情報やREADMEを参照したと説明し、著者自身は実行していないと明記している。したがって、対応環境、容量、機能、速度は記事および記事が紹介する作者の説明・計測として扱い、独立に確認された動作結果とは区別する。Mac・Intel GPUの速度、配布実行ファイルの署名やハッシュ確認方法は記事内で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（記事が参照するh3image-ncnn-vulkan READMEの仕様・作者計測を含む）: https://make-profit.net/2026/11/17/genai-lab-103-h3image-ncnn-vulkan-minimax-h3-image-without-cuda-pytorch-single-executable-amd-radeon-rx-9060-xt-4-57s-per-step-intel-mac-cpu-10-reference-images-94gb-weights-vram-1gb-streaming/

## 変更履歴

- 2026-12-23: 初回登録

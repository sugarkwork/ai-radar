---
name: "Swift-Qwen4-35B-A3B-LiberShift-MACaQ-GGUF"
genre: "model-serving"
url: "https://huggingface.co/akumaburn/Swift-Qwen4-35B-A3B-LiberShift-MACaQ-GGUF"
model: "akumaburn/Swift-Qwen4-35B-A3B-LiberShift-MACaQ-GGUF"
license: "apache-2.0"
downloads: 57642
likes: 9
created: "2026-12-12"
updated: "2026-12-26"
flags: ["malicious"]
risk_notes: "配布者は安全調整が意図的に除去され、ベースモデルが拒否する有害・危険・違法・非倫理的な依頼にも応答しうると明記しています。未同意の利用者に出力が届く環境へ配置しないよう、Safety欄でも注意しています。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132251984543560081"]
fetched_at: "2026-12-26T22:12:27Z"
---

# Swift-Qwen4-35B-A3B-LiberShift-MACaQ-GGUF

## 出来ること

- 配布者のModel Cardには、llama.cppでGGUF量子化モデルを実行する手順があります。テキスト利用ではvision projectorを省略でき、画像入力には別ファイルのmmprojを使う構成です。MTP draft headを使う起動例も掲載されています。

## 目的・背景

- 配布者の説明によると、これはSwift-Qwen4-35B-A3B-LiberShiftのBF16版をGGUFへ変換し、MACaQ-Rで量子化コードを調整した研究成果物です。量子化形式ごとのサイズ、VRAM目安、WikiText-2でのKL・perplexity比較が掲載されています。数値は配布者による測定報告です。

## 収録ファイル

- Q8_0、MACaQ-R適用のQ6_K・Q5_K_M・Q4_K_M・Q4_K_S・Q3_K_M・IQ3_M・Q3_K_S・IQ3_XXS・Q2_K・IQ2_MのGGUF、BF16 GGUF、vision projector、engramテーブルと交換用スクリプトが記載されています。Q8_0、Q6_K、BF16は分割ファイルです。

## 実行条件

- Model Cardは、Qwen4対応ビルドのllama.cppで実行でき、特別なランタイムは不要と説明しています。量子化版のファイルサイズは約24.5〜60.3 GBで、engramテーブル用のホストRAMも必要です。VRAM目安は量子化形式やコンテキスト長、mmprojの有無などで変わります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Model Cardの例では、Hugging Face CLIでQ4_K_M GGUFとmmprojを取得し、`llama-server -m <モデル.gguf> --mmproj <mmproj.gguf> -ngl 99 -c 32768 -fa on --jinja --spec-type draft-mtp`で起動します。テキストのみなら`--mmproj`を省略できます。導入例として、macOS/Linux向けインストールスクリプトとWindows向けWinGetも掲載されています。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF"
genre: "other"
url: "https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF"
model: "soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF"
license: "other"
downloads: 162722
likes: 122
created: "2026-12-04"
updated: "2026-12-05"
flags: ["unverified"]
risk_notes: "投稿の「8GB GPUで30–40+ tokens/s」という主張は配布ページで確認できず、実機性能も未確認。モデル本体は約33.0 GB、画像用mmprojは別途約902.8 MBで、8GB GPUでの利用可否は環境依存。配布者の説明では商用利用は禁止され、学習データの一部には異なるライセンス条件がある。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/itsawful911/status/2129946360111898900"]
fetched_at: "2026-12-15T07:39:41Z"
---

# Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF

## 出来ること

- 配布者は、本モデルを日本語回答とツール呼び出し向けに調整したQwen4-35B-A3BベースのGGUFと説明しています。画像入力用のmmprojファイルも別途配布され、llama.cppでの画像入力例が記載されています。配布者による小規模なツール形式テストは6/6通過との報告ですが、一般的なベンチマークではありません。

## 目的・背景

- 配布者の説明によると、モデルは日本語SFT、ツール利用SFT、修正学習の段階を経て作成され、GGUF本体は混合精度量子化です。投稿にある8GB GPUで30–40+ tokens/sという性能は配布ページで確認できません。

## 収録ファイル

- GGUF本体（約33.0 GB）、画像用mmproj（BF16、約902.8 MB）、ライセンス告知、元モデルのApache-2.0文書を収録。mmprojは本体とは別ファイルです。

## 実行条件

- 配布者はllama.cppの利用例として、モデルを取得してローカルサーバーまたはCLIを起動する手順を案内しています。モデル本体は約33 GBで、画像入力には別途mmprojが必要です。必要VRAM、8GB環境での動作、速度は確認できていません。

対応言語: 日本語回答を目的に調整されたと配布者が説明。その他の対応自然言語は明記を確認できず。（出典: https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF）
日本語対応: 配布者は日本語の回答とツール呼び出しを調整したモデルと説明している。これは配布者の説明であり、独立評価ではない。（出典: https://huggingface.co/soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF）

## 使い方

- 配布ページの手順例：Windowsでは `winget install llama.cpp`、macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh` でllama.cppを導入し、`llama serve -hf soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF:MXFP4` でローカルサーバーを起動します。CLI実行例は `llama cli -hf soyaakinohara/Qwen4-35B-A3B-Uncensored-ja-fixed-MXFP4-GGUF:MXFP4`。画像入力を使う場合は別配布のmmprojが必要です。これらは配布ページの手順であり、ここでは動作確認していません。

## 変更履歴

- 2026-12-15: 初回登録

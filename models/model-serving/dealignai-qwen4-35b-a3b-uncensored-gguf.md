---
name: "Qwen4-35B-A3B-UNCENSORED-GGUF"
genre: "model-serving"
url: "https://huggingface.co/dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF"
model: "dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF"
license: "other"
downloads: 1659900
likes: 599
created: "2026-12-04"
updated: "2026-12-06"
flags: ["unverified"]
risk_notes: "READMEのライブ検証・性能記述は配布者による報告で、この確認では独立に再現していない。必要な実行環境や十分なメモリ量は実行構成に依存する。第三者ホスト型推論サービスには別途書面合意が必要とREADMEに記載。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/wquguru/status/2129430894322794936"]
fetched_at: "2026-12-15T07:47:04Z"
---

# Qwen4-35B-A3B-UNCENSORED-GGUF

## 出来ること

- Qwen4-35B-A3Bを基にしたllama.cpp向けGGUF量子化モデル。READMEではQ8_0、Q6_K、Q4_K_M、IQ2_XXSを掲載し、別ファイルのBF16 mmprojによる画像・動画入力、MTP投機デコード用ドラフトヘッド、Engramテーブルの差し替え方法も説明している。これらの動作・性能確認は配布者の報告。投稿が紹介するQ4比較点は評価者による第三者評価で、汎用的な品質を保証するものではない。

## 目的・背景

- 配布者は、モデル編集後にImMatrixを再校正し、重要テンソルをBF16で保護した量子化版として公開している。READMEには、コミュニティ評価者Yamada_RyooooによるQ4_K_M比較で本モデルが10モデル中総合1位、73.62点だったとの紹介がある。これは掲載者が引用する評価結果であり、この確認で独立検証したものではない。

## 収録ファイル

- READMEの一覧ではQ8_0、Q6_K、Q4_K_M、IQ2_XXSのGGUF本体、BF16 mmproj、複数精度のMTPドラフトヘッド、Engramテーブルを掲載。README記載のファイルサイズ例はQ4_K_M本体37.4 GB、BF16 mmproj約861 MB、Q4_K_M MTP 1.3 GB。

## 実行条件

- READMEはllama.cppでの利用を案内し、Q4_K_M本体、MTPヘッド、mmprojを組み合わせるサーバー起動例として、コンテキスト長131072、GPUレイヤー指定-ngl 999、Flash Attention、mmap/lazy mode、Qwen4のtemperature=1.0、top-p=0.95、top-k=20を掲載。実際に必要なGPU/メモリ、OS、llama.cppの対応版は構成ごとに確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README例: `llama-server -m Qwen4-35B-A3B-Q4_K_M.gguf -md mtp-Qwen4-35B-A3B-Q4_K_M.gguf --mmproj mmproj-Qwen4-35B-A3B-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 3 -ngl 999 -fa on --load-mode mmap --lazy-mode on -c 131072 --jinja --temp 1.0 --top-p 0.95 --top-k 20 --host 0.0.0.0 --port 8080`。これはREADME記載の手順であり、ここでは実行していない。READMEは別途、llama.cppのビルド後に`./build/bin/llama serve -hf dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF:Q4_K_M`で起動する簡易例も掲載。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "AtomicChat Hy4-flash GGUF（64GB向け量子化）"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Hy4-flash-GGUF"
model: "AtomicChat/Hy4-flash-GGUF"
license: "other"
downloads: 11186
likes: 47
created: "2026-11-18"
updated: "2026-11-18"
flags: ["unverified"]
risk_notes: "配布者はMacでのメモリ実測をしていないと明記している。品質比較は配布者による8x A100環境での次トークン一致率等で、当該量子化版の一般タスクベンチマークは未実施。配布ページ記載時点では必要なllama.cpp PRは未マージとされており、指定コミットでのビルドが必要。ライセンスはTencent Hy Licenseで、一定規模を超えるサービス等には追加条件があると配布者が説明しているため、用途に応じ原文を確認すること。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2123105260873146452"]
fetched_at: "2026-12-24T06:45:54Z"
---

# AtomicChat Hy4-flash GGUF（64GB向け量子化）

## 出来ること

- Hy4-flashのGGUF量子化版をローカルで推論するための配布物。配布ページはテキスト・画像入力と1Mトークンコンテキストをモデルの仕様として説明し、手動確認例として英語・中国語の応答、推論、Pythonコード生成、画像説明、ツール呼び出しを挙げている。これらの応答例と品質評価は配布者の報告であり、独立検証ではない。

## 目的・背景

- 配布者は、Engramテーブルを別ファイルにしてホスト側に置き、専門家層などを約2.3bit、その他を主にQ8_0で量子化することで、64GB機で扱えるようにした実験的ビルドと説明している。ファイル本体は49.05GB、Engramテーブルは35.64GB。CUDA環境でビジョンプロジェクターと32Kコンテキストを使った際のGPUメモリ使用量は51.4GBと報告されている。Macでは実測していない。

## 収録ファイル

- 主モデル `Hy4-flash-AD-IQ2_S-IQ2_XXS-00001-of-00002.gguf`、Engramテーブル `Hy4-flash-AD-IQ2_S-IQ2_XXS-00002-of-00002.gguf`、画像入力用 `mmproj-Hy4-flash-F16.gguf`。配布ページによると、llama.cppには主モデルの先頭ファイルを指定し、Engram側は自動で読み込ませる。

## 実行条件

- Hy4-flash対応を含むllama.cppが必要。配布ページはPR #32517由来のコードをコミット `0a054d0b` にチェックアウトしてビルドする方法を掲載。一般配布版のllama.cpp、LM Studio、Ollamaでは当該ファイルを読み込めないと配布者は記載している。64GB Mac向けGPUメモリ制限の設定例もあるが、Macでの実測結果は提示されていない。

対応言語: 配布者の手動確認では英語と中国語の短い応答例が記載されている。モデルの言語対応範囲を網羅した一次資料上の一覧は確認できない。（出典: https://huggingface.co/AtomicChat/Hy4-flash-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの手順例：`git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp` の後、`git fetch origin pull/32517/head:hy4-flash && git checkout 0a054d0b`、`cmake -B build && cmake --build build --config Release -j` でビルドする。続いて `./build/bin/llama-server -m Hy4-flash-AD-IQ2_S-IQ2_XXS-00001-of-00002.gguf --mmproj mmproj-Hy4-flash-F16.gguf -ngl 99 -ot 'per_layer_token_embd\.weight=CPU' -c 32768 --jinja --temp 0.9 --top-p 1.0` で起動する。直接回答向けの `reasoning_effort` 設定例と、MacでGPUメモリ上限を調整するコマンドも配布ページに記載されている。

## 変更履歴

- 2026-12-24: 初回登録

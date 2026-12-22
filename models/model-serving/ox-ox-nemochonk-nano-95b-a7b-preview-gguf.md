---
name: "NemoChonk-Nano-95B-A7B-Preview GGUF"
genre: "model-serving"
url: "https://huggingface.co/ox-ox/NemoChonk-Nano-95B-A7B-Preview-GGUF"
model: "ox-ox/NemoChonk-Nano-95B-A7B-Preview-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "実機での動作・再現性は未確認。ページ記載のM3 Maxでの速度や長文検索結果は作者による測定報告であり、独立検証ではない。記載の実行例は128 GB Mac環境を含む。"
downloads: 47597
likes: 4
created: "2026-12-17"
updated: "2026-12-17"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134168360334090735"]
fetched_at: "2026-12-22T12:27:34Z"
---

# NemoChonk-Nano-95B-A7B-Preview GGUF

## 出来ること

- Mistral NemoChonk Nano 95B-A7B Previewの重みをGGUF形式でllama.cppから利用するモデル配布物。ページにはllama-serverによるローカルサーバー起動手順があり、画像入力用のvision encoderと投機的デコード用MTP draftは任意ファイルとして案内されている。

## 目的・背景

- 作者は、元のMXFP4 expert重みを維持し、trunkをBF16としたGGUFを提供すると説明している。llama.cpp側のNemoChonk対応は、公式PR #35028でmasterへマージ済み。

## 収録ファイル

- モデルページの説明では、master向けの本体GGUFは2分割で合計58.0 GB、任意のMTP draftは5.1 GB、vision encoderは3.4 GB。MTP head内蔵の別形式は作者の独自ブランチ向けとして区別されている。

## 実行条件

- ページのmaster向け手順はllama.cppをソースからビルドし、llama-server、llama-cli、llama-mtmd-cliを生成する。モデル本体は2分割ファイルの1つ目を指定する。作者は128 GB Macでの利用例を記載しているが、必要メモリは実行設定や環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページ記載のllama.cpp master向け手順：`git clone https://github.com/ggml-org/llama.cpp`、`cd llama.cpp`、`cmake -B build`、`cmake --build build --config Release -j --target llama-server llama-cli llama-mtmd-cli`。続けて `hf download ox-ox/NemoChonk-Nano-95B-A7B-Preview-GGUF --include "NemoChonk-Nano-95B-A7B-Preview-BF16-MXFP4-0000*" "mtp-*" "mmproj-*" --local-dir .` を実行し、`./build/bin/llama-server -m NemoChonk-Nano-95B-A7B-Preview-BF16-MXFP4-00001-of-00002.gguf -ngl 99 -c 16384 --jinja` で起動する。画像入力には `--mmproj mmproj-NemoChonk-Nano-95B-A7B-Preview-BF16.gguf`、MTPには `-md mtp-NemoChonk-Nano-95B-A7B-Preview-BF16.gguf --spec-type draft-mtp --spec-draft-n-max 1` を追加する手順が示されている。

## 変更履歴

- 2026-12-22: 初回登録

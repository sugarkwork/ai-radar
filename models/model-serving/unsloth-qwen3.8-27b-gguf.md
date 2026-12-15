---
name: "Unsloth Qwen3.8-27B GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/Qwen3.8-27B-GGUF"
model: "unsloth/Qwen3.8-27B-GGUF"
license: "apache-2.0"
downloads: 9461757
likes: 6229
created: "2026-08-13"
updated: "2026-11-12"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121348637447893359"]
fetched_at: "2026-12-15T07:06:31Z"
---

# Unsloth Qwen3.8-27B GGUF

## 出来ること

- Qwen3.8-27BをGGUF形式で配布するモデルリポジトリ。READMEは画像・動画理解、thinking制御、長いコンテキストへの対応を説明している。これらは配布者の説明で、独立した性能検証を示すものではない。

## 目的・背景

- READMEはUnsloth Dynamic v3.1について、他の量子化モデルより平均精度が5〜10%高いと主張し、ベンチマークを挙げている。これは配布者による主張であり、独立実測として確認したものではない。

## 収録ファイル

- READMEにはUD-IQ1_S、UD-Q4_K_M、UD-Q4_K_XL、Q8_0、BF16などの量子化バリアントとファイルサイズが掲載されている。

## 実行条件

- READMEはmacOS/Linuxでのインストールスクリプト、WindowsのWinGet、ソースビルド、Docker、Ollamaなどの方法を掲載。必要なメモリやGPUなど個別環境の条件は確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README掲載のllama.cpp例では、macOS/Linuxは `curl -LsSf https://llama.app/install.sh | sh`、Windowsは `winget install llama.cpp` の後、`llama serve -hf unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M` でサーバーを起動するか、`llama cli -hf unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M` で推論する。

## 変更履歴

- 2026-12-15: 初回登録

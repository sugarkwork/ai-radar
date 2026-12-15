---
name: "OrcaRouter Qwen4-35B-A3B-abliterated-GGUF"
genre: "model-serving"
url: "https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF"
model: "orcarouter/Qwen4-35B-A3B-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "README記載の拒否率・能力評価はBF16版を対象としており、このGGUFビルドでの拒否率や能力を示す実測ではない。README自身も、長文脈での忠実度、コーディング・エージェント評価、NVIDIA以外での速度は未測定とし、CPU・Apple Metalでは未実行としている。"
downloads: 447540
likes: 1664
created: "2026-12-04"
updated: "2026-12-09"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/wquguru/status/2129430894322794936"]
fetched_at: "2026-12-15T07:45:48.636744+00:00"
---

# OrcaRouter Qwen4-35B-A3B-abliterated-GGUF

## 出来ること

- Qwen4-35B-A3Bをベースに拒否機構を編集したGGUFモデルを、llama.cppなどでローカル実行する手順がREADMEに掲載されている。READMEでは、33 GB版・31 GB版、ディスク上のn-gramテーブル読み込み、MTP投機デコードを説明している。拒否率などの評価値は配布者の記述であり、GGUF版の独立実測結果としては扱わない。

## 目的・背景

- 配布者は、このモデルを解釈可能性、安全性研究、拒否機構の研究、レッドチーム演習、堅牢性評価向けとして説明し、安全性のガードレールが大幅に低下していると注意している。

## 収録ファイル

- README記載の主なファイルは、Qwen4-35B-A3B-abliterated-Mix-33G.gguf（33.10 GB）とQwen4-35B-A3B-abliterated-Mix-31G.gguf（30.88 GB）。各ファイルにはチャットテンプレート、MTPヘッド、サンプリング設定が含まれるとされ、配布者はテキスト専用ビルドと説明している。

## 実行条件

- READMEはllama.cpp b12969以降を要件として示し、ビルドはb12973で作成・テストしたと記載。Mix-33Gについて、配布者は32Kコンテキスト時にGPUメモリ22.5 GBと説明している。CUDA環境以外での動作はREADME上で確認できず、CPU・Apple Metalでは未実行とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README掲載のllama.cpp手順（CUDAビルド例）：

```sh
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout b12973
cmake -B build -DGGML_CUDA=ON && cmake --build build -j --target llama-server llama-cli
hf download orcarouter/Qwen4-35B-A3B-abliterated-GGUF Qwen4-35B-A3B-abliterated-Mix-33G.gguf --local-dir ./qwen4-gguf
llama-server -m qwen4-gguf/Qwen4-35B-A3B-abliterated-Mix-33G.gguf -ngl 99 -c 32768 --jinja --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

READMEでは、macOSはMetal有効の通常ビルド、CPU専用は通常ビルドの例も示す。MTP投機デコードを使う場合は`--spec-type draft-mtp --spec-draft-n-max 2`を追加する手順が記載されている。ここでは手順の掲載を確認したもので、実行検証はしていない。

## 変更履歴

- 2026-12-15: 初回登録

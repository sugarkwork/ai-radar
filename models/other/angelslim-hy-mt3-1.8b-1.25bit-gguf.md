---
name: "AngelSlim/Hy-MT3-1.8B-1.25bit-GGUF"
genre: "other"
url: "https://huggingface.co/AngelSlim/Hy-MT3-1.8B-1.25bit-GGUF"
model: "AngelSlim/Hy-MT3-1.8B-1.25bit-GGUF"
license: "apache-2.0"
downloads: 909
likes: 4
created: "2026-12-17"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "モデルカード記載の速度はApple Silicon Mac・CPU 8スレッドで作者が測定した値であり、独立検証ではない。1.25bit版のベンチマーク表の指標・条件は、このカード内では十分に説明されていない。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2133760438076633421"]
fetched_at: "2026-12-24T13:23:29.749778+00:00"
---

# AngelSlim/Hy-MT3-1.8B-1.25bit-GGUF

## 出来ること

- 多言語翻訳モデルHy-MT3 1.8Bの1.25bit相当GGUF量子化版を、llama.cppなど対応アプリでローカル実行するための配布物。モデルカードはHy-MT3の対応言語を102言語とし、日本語も一覧に含めている。

## 目的・背景

- 配布者の説明では、このファイルはAngelSlimのHy-MT3 1.8B翻訳チェックポイントを約1.31 bpwの三値GGUFに量子化したもの。基礎モデルはTencentのHy-MT3-1.8B。

## 収録ファイル

- Hugging Faceのファイル一覧には462 MBのGGUFファイルが掲載されている。

## 実行条件

- モデルカードによると、llama.cppではSTQ1_0三値量子化カーネルを含むビルドが必要。カードにはPR #22836を取得・マージしてビルドする手順がある。macOS/Linux、Windows、Docker、Ollama等の起動例も記載されている。

対応言語: モデルカード記載ではHy-MT3は102言語対応。言語一覧はHy-MT2由来33言語、中国語方言・少数言語5言語、新規64言語に分けられている。（出典: https://huggingface.co/AngelSlim/Hy-MT3-1.8B-1.25bit-GGUF）
日本語対応: モデルカードの対応言語一覧にJapanese（ja）が含まれる。（出典: https://huggingface.co/AngelSlim/Hy-MT3-1.8B-1.25bit-GGUF）

## 使い方

- llama.cppのCLI例では、GGUFを指定し、翻訳指示をプロンプトに渡して実行する。例: `./build/bin/llama-cli --model Hy-MT3-1.8B-1.25bit.gguf -p "Translate the following segment into Chinese, without additional explanation: Hello" --jinja -ngl 0 -n 64 -st`。モデルカード記載の手順・性能値は配布者による説明で、独立した動作確認ではない。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Muse-Glimmer-1.5-30B-Nagi-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF"
model: "nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF"
license: "apache-2.0"
downloads: 33257
likes: 36
created: "2026-12-23"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "ベンチマークや量子化品質の数値は配布者による評価で、独立した再測定は確認していない。配布元のNAGI-VCQ推奨は10–12GB VRAMまたは16GB MacBook・16K contextであり、16GB VRAM推奨とは確認できない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138060204101042642"]
fetched_at: "2026-12-31T21:38:25+00:00"
---

# Muse-Glimmer-1.5-30B-Nagi-GGUF

## 出来ること

- Muse-Glimmer 1.5 30Bを量子化したGGUFモデル。配布元はエージェントおよびコーディング用途を掲げ、NAGI-VCQ版について7.72 GiB・2.381 bpwと記載している。llama.cppでのローカル実行例が掲載されている。

## 目的・背景

- 配布元は、モデル重みのサイズを抑えつつ複数の量子化ビルドを提供する目的で公開している。NAGI-VCQについて配布者は比較評価の結果を報告している。各ベンチマークの数値は配布元の記載であり、独立評価として扱わない。

## 収録ファイル

- モデルカードにはNAGI v3 Omega、NAGI v2、NAGI-VCQのGGUFビルドが記載されている。NAGI-VCQは`Muse-Glimmer-1.5-30B-Nagi-VCQ-2p38bpw.gguf`（7.72 GiB）。画像入力には別途mmprojファイルが案内されている。

## 実行条件

- 配布元のNAGI-VCQ目安は10–12GB VRAM、または16GB MacBookで16K context。llama.cppで`llama-server -hf`を使う実行例があり、メモリが厳しい場合はコンテキスト長を下げる案内もある。実際の必要メモリや速度は環境によって異なり、ここでは独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppを用意し、モデルカード記載の例に従って`llama-server -hf nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF -hff Muse-Glimmer-1.5-30B-Nagi-VCQ-2p38bpw.gguf -ngl 99 -fa on --jinja -c 16384`を実行する。起動後は案内されたローカルのWeb UIに接続する。これは配布元の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-31: 初回登録

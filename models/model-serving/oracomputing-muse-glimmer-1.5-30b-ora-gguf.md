---
name: "Muse-Glimmer-1.5-30B-Ora-GGUF"
genre: "model-serving"
url: "https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF"
model: "oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF"
flags: ["unverified"]
risk_notes: "速度・ベンチマーク・日本語や画像を含む動作確認は配布者およびAbyss作者の報告。こちらで実機再現はしていない。配布者のベンチマークはvLLM上の評価でllama.cppのカーネル性能を評価しておらず、画像入力も未評価と記載。"
downloads: 0
likes: 26
created: "2026-12-22"
updated: "2026-12-22"
license: "apache-2.0"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/zephel01_vc/status/2135407123534381287"]
fetched_at: "2026-12-23T01:09:19.075155+00:00"
---

# Muse-Glimmer-1.5-30B-Ora-GGUF

## 出来ること

- MetaのMuse-Glimmer-1.5-30Bを量子化したGGUFモデル。配布者は3.1bpw版を10.74 GB、2.5bpw版を8.88 GBと記載し、8ベンチマーク平均の元モデル比をそれぞれ100.1%、98.9%と報告している。100%超は改善ではなく測定ノイズとの説明もある。Abyss作者はRTX 5090での生成速度などを比較報告している。これらは公開者の評価結果であり、独立実測ではない。

## 目的・背景

- Ora Computingは、層ごとの量子化感度を測定し、サイズ予算内で層ごとにGGUF形式を割り当ててから、校正データを使った後学習量子化を行ったと説明している。Abyss作者は、対象の配布物をAbyssから利用できるようにしたリリースを公開している。

## 収録ファイル

- 配布ページ記載の主モデルは3.1bpw GGUF（10.74 GB）と2.5bpw GGUF（8.88 GB）。画像エンコーダはこのリポジトリには含まれず、配布ページではUnslothのGGUFリポジトリにある別ファイル（BF16、3.9 GB）を案内。DFlash-2ドラフター（1.9 GB）はMetaのINT4版のファイルとして説明されている。

## 実行条件

- 配布者のllama.cpp手順はv1.2.0でテスト済みと記載。例では65,536トークンのコンテキスト、q8_0 KVキャッシュ、全層GPU配置を指定し、ドラフター併用時は約2.6 GBのGPUメモリ増加とされる。必要メモリは重み以外にKVキャッシュと計算バッファも含む。Abyss作者は12〜16 GB NVIDIA GPU向けと記載し、RTX 5090での試験を報告。実際の可否・速度はGPUや設定に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例（3.1bpw、ドラフターなし）：
```sh
llama-server -hf oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF:3.1bpw -ngl 999 -fa on -c 65536 -ctk q8_0 -ctv q8_0 --temp 1.0 --top-p 0.95 --top-k 64 --port 8080
```
2.5bpw版はモデル指定を`:2.5bpw`に変更する。ドラフターを使う例では`--spec-type draft-dflash --spec-draft-n-max 4 -ngld 999`を追加する。配布者はこの設定でドラフターも同リポジトリから取得すると説明している。Abyssから使う場合の作者記載例は`./setup-deepseek.sh --model muse-glimmer-ora --download-model`、2.5bpwは`--quant 2.5bpw`を追加。

## 変更履歴

- 2026-12-23: 初回登録

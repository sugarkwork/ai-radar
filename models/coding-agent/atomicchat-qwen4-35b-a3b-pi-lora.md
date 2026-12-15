---
name: "AtomicChat Qwen4-35B-A3B Pi-LoRA"
genre: "coding-agent"
url: "https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Pi-LoRA"
model: "AtomicChat/Qwen4-35B-A3B-Pi-LoRA"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能評価はAtomic Chatによる報告であり、独立検証は未確認。カード記載のSWE-bench Pro Open Library 4件では合計出力トークンが129,936から125,843へ約3.2%減で、投稿の「同一タスクのトークン用量1.8倍減」は、カード記載のこの評価結果からは確認できない。"
downloads: 652664
likes: 64
created: "2026-12-06"
updated: "2026-12-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2130368371510456418"]
fetched_at: "2026-12-15T07:30:43.393355+00:00"
---

# AtomicChat Qwen4-35B-A3B Pi-LoRA

## 出来ること

- Qwen4-35B-A3BをPiコーディングエージェント用に調整したLoRAと、アダプターを統合済みのGGUFを提供する。モデルカード記載のUltraTerminal評価では、32タスクを3シードずつ実行し、アダプター版が96試行中85件、ベースモデルが79件を解決した。SWE-bench ProのOpen Library評価は4件のパイロットで、両モデルとも4件を通過し、合計エージェント実行時間はベースの41分42秒に対しアダプター版は27分59秒だった。これらは配布者が記載した評価結果であり、条件は評価ごとに異なる。

## 目的・背景

- 配布者によると、ベースモデルはエージェント実行中に作業を再確認し続ける傾向があり、Piエージェント内での追加学習により、その環境でのタスク実行効率を改善することを目的とする。

## 収録ファイル

- モデルカードにはstep 070のLoRAと、アダプターをscale 1で統合した5種類のスタンドアロンGGUFが記載されている。GGUFのダウンロードサイズはAD-IQ1-Quality 21.20 GB、AD-IQ2-Quality-v3 23.39 GB、AD-IQ4_XS 34.80 GB、AD-Q4-Quality 35.92 GB、AD-Q6_K 53.51 GB。AD-Q4-Qualityは2分割ファイルで、両方を同じディレクトリに置いて00001側を開く。

## 実行条件

- カードの例では`hf download`でAD-Q4-QualityのGGUFを取得し、`llama-server`を`--jinja -ngl 99 -c 16384`付きで起動する。記載例は計算資源が十分な環境を前提とし、実行時メモリはコンテキスト長やオフロード設定にも左右される。モデルをPEFTで読み込む場合は、カード記載のベースモデル`Qwen/Qwen4-35B-A3B`と`PeftModel`を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- GGUFの例：`hf download AtomicChat/Qwen4-35B-A3B-Pi-LoRA --include 'gguf/step-070/*-AD-Q4-Quality-*.gguf' --local-dir pi070`の後、カード記載のファイルパスを指定して`llama-server -m pi070/gguf/step-070/Qwen4-35B-A3B-Pi070-AD-Q4-Quality-00001-of-00002.gguf --jinja -ngl 99 -c 16384`を実行する。GGUFにはLoRAの更新が統合済みのため、別途アダプターを重ねると更新が二重に適用される。Piエージェントへの接続手順や必要なハードウェア条件の詳細は、この実行例だけでは確定できない。

## 変更履歴

- 2026-12-15: 初回登録

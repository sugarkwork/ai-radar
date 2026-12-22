---
name: "Qwen3.8-Flash-Next GSQ-RCO IQ3_S — uncensored, layers 6–41"
genre: "other"
url: "https://huggingface.co/rSalone/Qwen3.8-Flash-Next-GSQ-RCO-uncensored-L6-41-GGUF"
model: "rSalone/Qwen3.8-Flash-Next-GSQ-RCO-uncensored-L6-41-GGUF"
license: "other"
downloads: 68843
likes: 3
created: "2026-11-21"
updated: "2026-11-22"
flags: ["unverified"]
risk_notes: "性能ベンチマークは各1回の実行と配布者が記載。推論速度、VRAM・メモリ使用量、非英語プロンプトでの挙動は未測定。llama.cppでの動作はモデルカード上で未確認。日本語を含む対応言語の範囲は確認できない。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2135006802190516451"]
fetched_at: "2026-12-21T20:39:56Z"
---

# Qwen3.8-Flash-Next GSQ-RCO IQ3_S — uncensored, layers 6–41

## 出来ること

- 配布者によると、Qwen3.8-Flash-NextのGSQ-RCO IQ3_S量子化モデルをベースに、層6〜41の重みから拒否方向の成分を取り除いたモデル。配布者の評価では、HarmBenchの有害依頼240問中207問に応答した。これは配布者の試験結果であり、独立した評価ではない。

## 目的・背景

- 配布者は、拒否を起きにくくしながら編集による出力変化を小さくする目的で層6〜41を選んだと説明。配布者が報告する試験では各ベンチマークを1回実行し、層範囲の選定には拒否方向の算出に使った問題と1種類のエージェント作業を使用。一般の利用場面での効果は確認されていない。

## 収録ファイル

- READMEによるとGGUFファイル2個で合計84.5 GB。ベースはISTA-DASLabのGSQ-RCO IQ3_S。

## 実行条件

- モデルカード記載の試験環境はUbuntu 26.04.1 LTS、NVIDIA GeForce RTX 5090（VRAM 32 GB）、AMD Ryzen 9 9950X3D、DDR5 128 GB（Strataを動かすDockerコンテナは88 GB上限）、NVIDIA driver 610.57.04 / CUDA 13.0、Strata 0.2.15。主な設定はコンテキスト長256K、int8 KV cache、MTP投機的デコード。配布者は他環境での確認はしておらず、VRAM・メモリ使用量と推論速度も測定していないと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の手順：`hf download rSalone/Qwen3.8-Flash-Next-GSQ-RCO-uncensored-L6-41-GGUF --local-dir l641` で取得し、Strata 0.2.15のディレクトリで `python tools/iq_pack.py --gguf l641/Qwen3.8-Flash-Next-GSQ-RCO-uncensored-L6-41-IQ3_S-00001-of-00002.gguf --out <packs>/l641` を実行して、このモデルのGGUFからpackを作成する。元の配布GGUFから作ったpackは使えないとREADMEに記載。起動時は新しいpackを`--pack`、shard 1を`--native`、shard 2を`--ple-gguf`に指定する。画像入力にはISTA-DASLab配布の`mmproj-Qwen3.8-Flash-Next-BF16.gguf`と`--vision`が必要と記載。READMEはllama.cppでの動作を未確認としている。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "BroomAI/Gemma-4-26B-A4B-1.58-Bitnet-CPU"
genre: "model-serving"
url: "https://huggingface.co/BroomAI/Gemma-4-26B-A4B-1.58-Bitnet-CPU"
model: "BroomAI/Gemma-4-26B-A4B-1.58-Bitnet-CPU"
license: "other"
flags: ["unverified"]
risk_notes: "ベンチマークと品質評価はモデルカード上の作者報告で、独立検証は未確認。consumer CPUでの性能予測や品質保持の記述も独立確認されていない。ライセンス表示はページ上で「gemma」だが、適用条件の詳細はNOTICE参照とされているため、利用前に同梱条件を確認すること。"
downloads: 287
likes: 7
created: "2026-12-09"
updated: "2026-12-09"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2130651174819037360"]
fetched_at: "2026-12-28T12:41:40.885958+00:00"
---

# BroomAI/Gemma-4-26B-A4B-1.58-Bitnet-CPU

## 出来ること

- モデルカードでは、テキスト生成・コーディング・推論と画像入力を扱うマルチモーダルモデルとして説明されている。作者は26B級MoEモデルの重みを三値量子化した独自`.broom`形式で配布し、CPUのみで動かすC++17エンジンを同梱すると説明。

## 目的・背景

- 大きなモデルをGPUなしのCPU環境で実行することを目的に、MoEエキスパートを1.58-bit ternary形式にし、独自のバイナリコンテナとAVX2推論エンジンを用意したと作者は説明している。

## 収録ファイル

- カード記載の収録物は、`.broom`形式のモデル、C++エンジンのヘッダ・CLIソース・Makefile、Kaggleデモノートブック、画像アセット、設定・トークナイザ関連ファイルなど。

## 実行条件

- カード記載ではC++17、AVX2対応CPUを使い、Python・PyTorch・GPUなしで実行可能。画像入力はP6 PPM形式をCLIに渡す例がある。作者のベンチマーク環境は4コア2.20 GHz Xeon。ほかのCPUでの性能は実測未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では`cd engine`後に`make`でビルドし、`./broom_cli ../gemma4_26b_a4b_profile_c.broom --prompt "..."`でテキスト生成する。画像は`--image photo.ppm --vision-tokens 70 --prompt "..."`の形式で指定する。

## 変更履歴

- 2026-12-28: 初回登録

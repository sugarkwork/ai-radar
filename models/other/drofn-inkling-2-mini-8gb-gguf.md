---
name: "Inkling-2-Mini 8GB GGUF"
genre: "other"
url: "https://huggingface.co/drofn/Inkling-2-Mini-8GB-GGUF"
model: "drofn/Inkling-2-Mini-8GB-GGUF"
license: "apache-2.0"
downloads: 10231
likes: 7
created: "2026-11-22"
updated: "2026-11-22"
flags: ["unverified"]
risk_notes: "配布者の測定はRTX 4060 8GB・Windowsなど記載の環境に限られ、別環境での適合や性能は未確認。量子化ファイルは原モデルと異なる出力を示すことがあり、タスク評価は実施されていない。配布者は公開README上で、同サイズでは別配布者のファイルの方が品質面で優れると記載している。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138060204101042642"]
fetched_at: "2026-12-31T21:37:36Z"
---

# Inkling-2-Mini 8GB GGUF

## 出来ること

- 26.4Bパラメータ（3.4B active）のInkling-2-Miniを、8GB GPUで32K・48K・64Kコンテキスト向けに動かすGGUF量子化ファイルを配布。配布者はRTX 4060 8GBで各設定を測定し、32K版では長い入力後のメモリ使用量や生成速度も掲載している。画像入力用mmprojも別ファイルで提供。

## 目的・背景

- 8GB GPUのVRAM内に重みと指定コンテキストを収めることを目的に、コンテキスト長ごとにサイズの異なる混合精度GGUFを用意したもの。配布者の説明では、埋め込みテーブルはllama.cppでホストRAMに置く。約2bit/weightの量子化による品質低下があり、配布者の比較では原モデルと同じtop tokenを選ぶ割合は88.6〜90.6%。これらの数値はタスク性能評価ではない。

## 収録ファイル

- 32K版 Inkling-2-Mini-8GB-32K.gguf（7.32 GB）、48K版（6.96 GB）、64K版（6.62 GB）。画像入力用のmmproj Q8_0/F16、MTP draft head Q8_0/F16、importance matrix、量子化レシピ、測定データ、Q2_0再エンコード用ツールもページに記載。ライセンスはApache-2.0（ベースモデルと同じ、と配布者が記載）。

## 実行条件

- 配布者は公式llama.cpp b12622で確認し、b12611を最低版として扱うよう説明。測定はWindows上のRTX 4060 8GB（アイドル時7,956 MiB空き、ディスプレイは別GPU）で実施。32K/48K/64Kの実行例はllama-server、全層GPU配置、q8_0 KV cacheなどの設定を示している。GPUの空きVRAMや他アプリの使用状況により、同じ設定が収まらない場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の手順に従いHugging Faceから目的のGGUFを取得し、llama-serverにモデルファイルとコンテキスト長を指定して起動する。例として32K版では `-ngl 99 -fit off -fa on -ctk q8_0 -ctv q8_0 -c 32768 -ub 32 -b 2048 -np 1 --jinja --cache-ram 0` を指定。48K/64Kでは `-c` をそれぞれ49152/65536にし、配布元は `-ub 16` を推奨。Windowsでは長い入力後にタスクマネージャーのShared GPU memoryを確認するよう案内している。

## 変更履歴

- 2026-12-31: 初回登録

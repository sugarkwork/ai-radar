---
name: "SenseNova-Loop-9B 6GB GGUF"
genre: "model-serving"
url: "https://huggingface.co/drofn/SenseNova-Loop-9B-6GB-GGUF"
model: "drofn/SenseNova-Loop-9B-6GB-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "6GB GPUでの実機動作は未確認。コンテキスト上限はRTX 4060を用いたllama-fit-paramsのシミュレーション値で、実際の空きVRAMはOS・ドライバー・他アプリにより変わる。KLDや同一トップトークン率はタスク精度を測る指標ではない。"
downloads: 893
likes: 2
created: "2026-11-18"
updated: "2026-11-22"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124021497278640131"]
fetched_at: "2026-12-26T10:03:57Z"
---

# SenseNova-Loop-9B 6GB GGUF

## 出来ること

- SenseNova-Loop-9Bのテキスト専用GGUF量子化版をローカル推論に利用できる。配布者は6GB NVIDIA GPUでの32K級コンテキストを想定し、公開ファイルは`SenseNova-Loop-9B-6GB-32K.gguf`（4.72 GB）。画像入力用のvision projectorは含まれない。

## 目的・背景

- 配布者はテンソル群ごとの感度を測ってビット配分する混合精度量子化を説明している。6GB-32K版について、Q8_0とのKLDや同一トップトークン率を標準量子化と比較した値を掲載。ただし、これらの指標はタスク精度を測定するものではない。

## 収録ファイル

- 主な配布物は`SenseNova-Loop-9B-6GB-32K.gguf`。ほかにimportance matrix、量子化レシピ、変換用パッチ、評価スクリプトと結果、Apache-2.0のLICENSEがある。

## 実行条件

- 配布ページが指定するCUDA対応のパッチ済みllama.cppフォークをビルドして使う。例ではCUDA、CMake、llama-serverとllama-cliを使用し、全レイヤーをGPUへオフロード、KVキャッシュをq4_0に設定している。配布者のシミュレーションでは、ディスプレイなしでq4_0 KV時39,680トークン、q8_0 KV時23,296トークン。6GB実機での測定値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の手順は、指定フォークを`sensenova-mtp-mhc-cuda`ブランチで取得し、コミット`cd78d55`をチェックアウト、CUDA有効でビルドする。次に`hf download drofn/SenseNova-Loop-9B-6GB-GGUF SenseNova-Loop-9B-6GB-32K.gguf --local-dir ./models`でGGUFを取得し、README記載の`llama-server`コマンドで起動する。実行例の詳細と設定の説明は配布ページを参照。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "MiniCPM5-15B-A2.5B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF"
model: "openbmb/MiniCPM5-15B-A2.5B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にある8K利用時の約10.7～11.7 GiBという必要メモリ推算は、確認した公式資料には記載がなく未確認。16GB環境での動作も独立確認していない。"
downloads: 557116
likes: 463
created: "2026-11-18"
updated: "2026-12-14"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136637527717020135"]
fetched_at: "2027-01-02T00:26:35.668670+00:00"
---

# MiniCPM5-15B-A2.5B-GGUF

## 出来ること

- MiniCPM5-15B-A2.5BのGGUF配布物。作者はQ4_K_Mを含む量子化ファイルを掲載し、llama.cppでローカル推論サーバーまたはCLIから使う手順を案内している。作者のモデル説明では、総パラメータ数15B、活性化パラメータ数2.5BのMoEで、端末内エージェント用途を想定。

## 目的・背景

- 端末内でのエージェント利用を想定したMiniCPM5-15B-A2.5Bを、GGUF形式とllama.cpp向けの導入手順で提供するモデルリポジトリ。用途や性能に関する説明は配布者の記述であり、この候補について独立評価したものではない。

## 収録ファイル

- 公式リポジトリにはBF16、Q8_0、Q4_K_MのGGUFファイルとREADMEがある。作者のllama.cpp資料ではQ4_K_Mファイルのディスクサイズを8.49 GiB（約9.12 GB）と記載。

## 実行条件

- 作者の案内では、llama.cppはb12847以降が必要。CUDAを使う場合はCUDA対応でビルドし、Apple SiliconのMetalまたはCPUのみの場合はCUDA指定を省く。Q4_K_Mのファイルサイズに加えてKVキャッシュや計算バッファ等のメモリが必要。8Kコンテキスト時の実際の総メモリ使用量や16GB機での動作は、確認した公式資料からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の例では、llama.cppをビルドしてQ4_K_Mファイルを取得後、`llama-server -m MiniCPM5-15B-A2.5B-Q4_K_M.gguf -a MiniCPM5-15B-A2.5B --port 8080 -ngl 99 -fa on --min-p 0 -c 8192 --jinja`で起動する。`-ngl 99`は全レイヤーをGPUへオフロードする指定で、VRAM不足時は値を下げる。詳しい手順と条件は作者のllama.cppガイドを参照。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "Agnes-3.1-Pro NVFP4 Basalt"
genre: "model-serving"
url: "https://huggingface.co/d0p3/Agnes-3.1-Pro-NVFP4-Basalt"
model: "d0p3/Agnes-3.1-Pro-NVFP4-Basalt"
license: "other"
flags: ["unverified"]
risk_notes: "配布者のRTX 4090・RAM 64 GB環境での速度測定は短い試行を各設定1回、実行順に行ったもので、配布者自身が統制比較ではないと説明している。長時間のエージェント処理では同カード・64 GB RAMで33.6 tok/sと記載。投稿文の「通常会話40→80、コード137→206 tok/s」は、モデルカードの測定条件ではNVFP4版ではなく8層重複除去を含むRTX 4090用ビルドの数値として説明されている。RAM 128 GBでの速度は未測定。"
downloads: 0
likes: 18
created: "2026-12-31"
updated: "2027-01-01"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2138904862184329280"]
fetched_at: "2027-01-02T09:27:15.111960+00:00"
---

# Agnes-3.1-Pro NVFP4 Basalt

## 出来ること

- Agnes-3.1-ProをNVFP4などで変換した、Basaltエンジン（qwen4expバックエンド）向けの110 GiB単一ファイルモデル。言語モデル、トークナイザー、チャットテンプレート、視覚エンコーダー、DFlash2ドラフターを含み、画像入力にも対応する構成。配布者は推測デコードの設定やルーティング優先設定で生成速度が変わると説明している。

## 目的・背景

- 配布者によるコミュニティ変換で、単一のRTX 4090で実行することを目標としている。Agnes AI、Qwen、incoaiによる公式配布・承認ではない。

## 収録ファイル

- モデルファイル `Agnes-3.1-Pro-NVFP4.basalt`（110 GiB）、必須のexpert profile `qwen4exp-56x512.prof`、設定例 `basalt_config.example.json`、チェックサム一覧、任意のランタイムabliterationベクトル `agnes-3.1-pro-ablate.gguf`、ライセンスおよびDFlash2のNOTICEを案内している。

## 実行条件

- モデルカード記載の導入手順はWindows x64のRTX 4090向けビルド（CUDA Toolkit 13.xが必要）またはBlackwell GPU向けBasalt v0.11.0以降を対象とする。測定環境はRTX 4090 24 GB、RAM 64 GB、NVMe SSD。モデルとプロファイル等で約110 GiBの保存領域が必要。配布者はRAM 128 GBで全expertをメモリに収める想定を示すが未測定。モデルカードは1,000,000コンテキストを設定可能とする一方、実際の試験は262,144までと明記。ライセンスはQwen Community License 1.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- BasaltフォルダーからHugging Face CLIでモデル、プロファイル、設定例、チェックサム一覧を取得し、必要に応じてSHA256SUMS.txtと照合してから `bin/basalt serve --config basalt_config.example.json` で起動する手順をモデルカードが掲載。Windowsでは `bin/basalt.exe` を使用する。プロファイルは実行に必要で、未指定だと `no expert profile for qwen4exp-56x512` で停止すると記載。サーバーのOpenAI/Anthropic互換APIは `http://127.0.0.1:8082`。

## 変更履歴

- 2027-01-02: 初回登録

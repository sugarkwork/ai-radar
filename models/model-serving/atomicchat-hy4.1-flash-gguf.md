---
name: "Hy4.1 Flash · Atomic Chat GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Hy4.1-flash-GGUF"
model: "AtomicChat/Hy4.1-flash-GGUF"
license: "other"
downloads: 25789
likes: 35
created: "2026-12-24"
updated: "2026-12-30"
flags: ["unverified"]
risk_notes: "Q3の実行確認はロードとlogitsまでで、GSQ-RCOの実機速度や一般的な会話品質は未確認。投稿の4K・約106～111GiBという必要容量は配布元資料で確認できず、128GB環境への適合は未確認。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2138838189263421840"]
fetched_at: "2027-01-01T19:50:45Z"
---

# Hy4.1 Flash · Atomic Chat GGUF

## 出来ること

- TencentのHy4.1 Flashをllama.cpp向けにテキスト専用GGUFへ変換・量子化した配布物。Q4のほか、実験的なGSQ-RCOのQ3、Q2、Q1ビルドを収録。Q3はBF16との診断テキスト比較で、Q2・Q1よりTop-1一致率が高かったと配布者は報告している。

## 目的・背景

- 巨大なモデル重みとEngramテーブルを複数のGGUFに分割して配布し、各ビルドのサイズ、量子化方法、診断結果を示す。配布元はQ3・Q2・Q1を実験的ビルドと位置付けている。

## 収録ファイル

- Q4は重み97.78 GBとEngram 35.64 GB、合計133.42 GB。Q3は72.21 GBと35.64 GB、合計107.85 GB。Q2は49.28 GBと35.64 GB、合計84.92 GB。Q1は39.32 GBと35.64 GB、合計74.96 GB。各ビルドは同じ行の2ファイルを使い、異なるビルド間でファイルを混ぜない。全ビルドでvision projectorとspeculative decoderは含まれない。

## 実行条件

- 配布元はllama.cpp b13681と、システムRAM上のEngramを使用したと記載。実行例はCUDA対応システムと十分なメモリを前提とする。KV cacheとランタイムバッファ用の追加メモリが必要。Tencent Hy License, Version 1.0が適用され、model-as-a-service事業には同ライセンス第10節の追加条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元READMEの手順では、選んだビルドの2ファイルを同じディレクトリに元のファイル名のまま置き、part 1を開く。llama.cppがpart 2のEngramテーブルを読み込む。GSQ-RCOビルドでは同じフォルダ内のチェックサム一覧と照合する。READMEにはHugging Face CLIを使うCUDA向けコマンド例もある。

## 変更履歴

- 2027-01-01: 初回登録

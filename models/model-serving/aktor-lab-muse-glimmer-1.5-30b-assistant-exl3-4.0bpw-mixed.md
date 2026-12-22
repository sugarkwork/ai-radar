---
name: "Muse-Glimmer-1.5-30B-assistant EXL3 4.0 bpw mixed"
genre: "model-serving"
url: "https://huggingface.co/aktor-lab/Muse-Glimmer-1.5-30B-assistant-EXL3-4.0bpw-mixed"
model: "aktor-lab/Muse-Glimmer-1.5-30B-assistant-EXL3-4.0bpw-mixed"
license: "apache-2.0"
flags: ["low-quality", "unverified"]
risk_notes: "モデルカード表示に「config.json: quantization_config.bits must be an int」という設定解析警告がある。カード記載のファイルや手順が実行可能かは確認していない。 tauと速度は配布者が記載した32プロンプトの評価結果で、独立測定ではない。ドメイン別tauの集計方法はカードに記載されていない。必要GPU・メモリ・OSなどの実行要件は確認できない。"
downloads: 491
likes: 0
created: "2026-12-19"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135361450415698007"]
fetched_at: "2026-12-22T17:49:26Z"
---

# Muse-Glimmer-1.5-30B-assistant EXL3 4.0 bpw mixed

## 出来ること

- Muse-Glimmer-1.5-30B-assistant向けのEXL3形式DFlash-2ドラフター。カードは混合量子化をk/v=6、fc+q/o=5、up=4、gate/down=3.5（実効3.99 bpw）と説明し、ExLlamaV3での利用を案内している。tauや生成速度の数値は配布者による評価報告。

## 目的・背景

- 配布者は、BF16ドラフターより小さいファイルサイズと高い受理率・デコード速度を目指した校正済み量子化ドラフターとして説明している。比較値はカード記載の32プロンプト評価条件に基づく。

## 収録ファイル

- カード記載のチェックポイントサイズは1.708 GB（1.590 GiB）。SHA256SUMS.txtを用いた検証手順が掲載されている。

## 実行条件

- カードはExLlamaV3 v1.7.4形式とし、MuseGlimmerForConditionalGenerationへ接続する際の互換性パッチ例を記載している。必要GPU、メモリ、OSなどの実行要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード掲載の手順は `hf download aktor-lab/Muse-Glimmer-1.5-30B-assistant-EXL3-4.0bpw-mixed --local-dir Muse-Glimmer-1.5-30B-assistant-EXL3-4.0bpw-mixed`、続けて対象ディレクトリへ移動し `sha256sum -c SHA256SUMS.txt` を実行するもの。カードはさらに、ExLlamaV3の `dflash2.py:_resolve_target` に `embed_norm` を検査して `embed_modules = 2` とする分岐を追加するパッチ例を載せている。

## 変更履歴

- 2026-12-22: 初回登録

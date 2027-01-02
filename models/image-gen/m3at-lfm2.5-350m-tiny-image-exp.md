---
name: "LFM2.5-350M-Tiny-Image-Exp"
genre: "image-gen"
url: "https://huggingface.co/m3at/LFM2.5-350M-Tiny-Image-Exp"
model: "m3at/LFM2.5-350M-Tiny-Image-Exp"
license: "other"
downloads: 0
likes: 35
created: "2026-12-31"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "モデルカードは本件を個人的な実験とし、厳密なベンチマークではないと説明している。記載された速度は作者による特定環境・設定での測定で、独立検証は未確認。ページのメタデータ上のlicenseは「other」だが、カード本文はLFM Open License v1.0と記載しているため、利用前にライセンス本文と適用条件を確認すること。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2138895345417322712"]
fetched_at: "2027-01-02T01:47:23.923083+00:00"
---

# LFM2.5-350M-Tiny-Image-Exp

## 出来ること

- 英語のテキスト指示から256×256画像を生成する実験的モデル。モデルカードでは3回のdenoising passを使うと説明している。PyTorch CLI、Apple Neural Engine向けのexporter、入力中に再描画するローカルWebデモが含まれる。

## 目的・背景

- 作者は、LFM2.5-350Mを基盤に、端末上でリアルタイム画像生成が可能か試すため数時間で作った個人的な実験と説明している。作者自身が本番向けのリリースでも厳密なベンチマーク研究でもないとしている。

## 収録ファイル

- モデルカードによると、重みと最小限の推論コードを収録。fp16 checkpointは1.8 GB、Apple Neural Engine向けexportは約1.0 GBと記載されている。

## 実行条件

- カードにはCUDA、MPS、CPUでの生成手順がある。Python 3.11以上が必要。Apple Neural Engine向けexportにはApple SiliconとmacOS 15以上が必要と記載。必要VRAMや他環境での性能は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布リポジトリをcloneしてuv syncを実行する（またはpip install -e .）。CLI例は `uv run python -m tiny_image_gen.sample . "a red fox in fresh snow, soft morning light" --out fox.png`。Pythonからは `Generator.load(".")` で読み込み、promptとseedを渡して生成する。Apple Siliconでは先に `uv run python -m tiny_image_gen.export .` を実行する手順が示されている。

## 変更履歴

- 2027-01-02: 初回登録

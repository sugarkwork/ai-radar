---
name: "revisa-0.8b-GGUF"
genre: "other"
url: "https://huggingface.co/manuelgscom/revisa-0.8b-GGUF"
model: "manuelgscom/revisa-0.8b-GGUF"
license: "apache-2.0"
downloads: 201
likes: 2
created: "2026-11-08"
updated: "2026-11-08"
flags: ["unverified"]
risk_notes: "精度・速度の数値は作者が示すベンチマーク結果で、独立した再測定ではない。ベンチマークにはWikipedia文章と合成メッセージが含まれ、実際のメールやチャットでの性能は異なる可能性がある。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130199205645844590"]
fetched_at: "2027-01-02T05:34:23.845591+00:00"
---

# revisa-0.8b-GGUF

## 出来ること

- スペイン語の文章を1文ずつ校正する、Qwen3.5-0.8Bベースの微調整モデル。誤りがなければ入力をそのまま返す設計で、作者はアクセント、誤字、同音異義語、文法上の一致などの訂正を挙げている。モデルカードの説明では、文体・明瞭さ・語調の提案は対象外。

## 目的・背景

- 作者は、スペイン語校正アプリ「revisa」で使うオフラインCPU向けモデルとして公開している。アプリREADMEによると、アプリはモデルの候補を決定的なルールで絞り、修正候補を確認してから適用する。これはアプリ側の説明であり、モデル単体に同じ仕組みが含まれることを示すものではない。

## 収録ファイル

- Hugging FaceのモデルカードにGGUF形式のQ4_K_M、529 MBを掲載。モデルカードはApache-2.0と記載。

## 実行条件

- モデルカードはCPU上でのオフライン校正を用途として説明している。アプリREADMEに記載された実行条件は、x86-64 CPUとAVX2、空きRAM約2 GB、モデル用ディスク529 MB。これらはrevisaアプリの条件であり、GGUF単体の全ランタイムに共通する要件とは確認できない。

対応言語: モデルカード記載の対応言語はスペイン語。（出典: https://huggingface.co/manuelgscom/revisa-0.8b-GGUF）
日本語対応: 日本語校正への対応は確認できず、モデルカードではスペイン語のみと明記。（出典: https://huggingface.co/manuelgscom/revisa-0.8b-GGUF）

## 使い方

- モデルカードでは入力文を校正し、訂正後の文または変更なしの文を出力する用途を説明。アプリでの利用手順は作者のrevisa READMEを参照。GGUF単体で使う場合の具体的なコマンドや推論設定は、確認した記載範囲では特定できなかった。

## 変更履歴

- 2027-01-02: 初回登録

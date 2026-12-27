---
name: "Heronetic 1 Nano Preview"
genre: "other"
url: "https://huggingface.co/Heronetic/heronetic-1-nano-preview"
model: "Heronetic/heronetic-1-nano-preview"
license: "apache-2.0"
downloads: 211
likes: 6
created: "2026-12-25"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "ベンチマーク値、効率・低遅延の説明、学習内容は作者の公開記述。独立検証は確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2136789879455396042"]
fetched_at: "2026-12-27T02:38:57.281138+00:00"
---

# Heronetic 1 Nano Preview

## 出来ること

- 英語のテキスト生成・分類向けのベース言語モデル。公式説明では、総パラメータ数218.1M、トークンごとに乗算される重み37.0M、コンテキスト長2,048トークン。チャット・指示追従向けの事後学習は未実施とされる。

## 目的・背景

- 公式記事によると、埋め込みテーブルを多く使い、推論時の計算量を抑える設計を意図したプレビュー版。公式が示すゼロショット評価はHellaSwag 35.48、ARC-Easy 45.45、ARC-Challenge 26.71、PIQA 63.66、ArithMark-3 38.00、Intelligence Index v1 18.45。いずれも作者公表値で独立測定ではない。

## 収録ファイル

- Hugging Face配布リポジトリ。公式記事は重みとカスタムコードが含まれると説明し、単一ファイル推論ライブラリ heronetic_nano.py にも言及している。

## 実行条件

- 公式利用例はPython、PyTorch、Transformersを使用し、カスタムコード読込のため trust_remote_code=True を指定する。別の単一ファイル推論ライブラリは torch と safetensors のみが必要と公式記事に記載。対応OSや必要メモリの記載は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式例では transformers の AutoTokenizer と AutoModelForCausalLM.from_pretrained にリポジトリ名 Heronetic/heronetic-1-nano-preview を渡し、trust_remote_code=True で読み込む。tokenizerで入力文を符号化し、model.generate で生成して tokenizer.decode で表示する。

## 変更履歴

- 2026-12-27: 初回登録

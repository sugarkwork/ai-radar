---
name: "Sage-A1.5-27B-Q6_K-GGUF"
genre: "agent-framework"
url: "https://huggingface.co/InternScience/Sage-A1.5-27B-Q6_K-GGUF"
model: "InternScience/Sage-A1.5-27B-Q6_K-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の8K利用時のVRAM推算（約23.4～25.4GiB）は公式ページで確認できず、同ページも実行時メモリとKVキャッシュは重みファイルのサイズに含まれないとしている。実際の必要量は設定や実行環境で変わる。"
downloads: 2420
likes: 2
created: "2026-12-22"
updated: "2026-12-23"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136974720771805564"]
fetched_at: "2027-01-02T00:31:17.214038+00:00"
---

# Sage-A1.5-27B-Q6_K-GGUF

## 出来ること

- 公式モデルカードは、複数段階の調査・分析・検証を要する科学タスク向けのdense 27Bモデルと説明している。サブエージェントへの委任、証拠に照らした検証、ツール利用などの機能も記載されている。掲載されているベンチマーク値は元のSage-A1.5-27Bチェックポイントの評価であり、このQ6_K量子化版での独立評価値ではない。

## 目的・背景

- Shanghai AI LaboratoryのSage-A1.5-27BをQ6_K形式に量子化したGGUF配布。モデルカードでは科学研究、分析、検証を複数段階で進める用途を掲げている。

## 収録ファイル

- 公式ページ記載のファイルは、Sage-A1.5-27B-Q6_K.gguf（20.89 GiB、Q6_K重み）、chat_template.jinja（10 KiB）、Sage-A1.5-27B-mmproj.gguf（0.86 GiB、画像入力用vision encoder/projector）。テキストだけで使う場合はmmprojを省略できる。

## 実行条件

- 公式手順はPATH上にllama-serverがある新しいllama.cppビルドとqwen35アーキテクチャ対応を要求する。起動例はコンテキスト長32768、parallel 1。より大きなKVキャッシュを確保できる場合は最大262144まで設定可能と記載されている。実行時メモリとKVキャッシュは重みファイルサイズに含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式手順ではHugging Face CLIでGGUFとchat_template.jinjaを取得し、画像入力を使う場合はmmprojも取得する。llama-server起動時に--jinjaと--chat-template-file ./chat_template.jinjaを指定する。テキスト・画像の起動例と、OpenAI互換APIへのcurlリクエストがモデルカードに掲載されている。

## 変更履歴

- 2027-01-02: 初回登録

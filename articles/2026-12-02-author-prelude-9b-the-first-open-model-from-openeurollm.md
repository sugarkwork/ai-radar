---
name: "Prelude 9B: the first open model from OpenEuroLLM"
genre: "article"
url: "https://openeurollm.eu/blog/prelude-announcement"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "ベンチマーク評価はコンソーシアム自身の報告で、独立した実測として確認したものではない。記事では学習データのうちannealing phase分は公開準備中とされている。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130211695809138902"]
fetched_at: "2027-01-02T05:34:12.328830+00:00"
---

# Prelude 9B: the first open model from OpenEuroLLM

## テーマ

- OpenEuroLLMが発表したPrelude 9Bと、その学習・公開内容および利用上の位置づけ。

## 著者の主張

- OpenEuroLLMはPrelude 9Bを、Qwen 3に近い36層のdense decoder-only構成を持つテキスト専用のベースモデルと説明している。記事によると、Leonardo上で約1,024 GPUを使い約10兆トークンで学習し、35言語を含むデータを使用した。モデル、各種チェックポイント、学習データ、設定・コード、W&Bログ、評価結果をApache 2.0で公開したとしている。記事は多言語ベンチマークでの順位も述べているが、これはコンソーシアムの評価報告である。モデルは指示調整・アラインメント・安全フィルタリング前のベースモデルで、チャット用途には追加調整と安全対策が必要と説明している。

## 裏取り・注意点

- 公式ブログ一覧には本記事の日付として2026年12月2日と表示されている。本文に記されたモデル仕様、学習規模、公開物、ベンチマーク評価、利用上の制約はOpenEuroLLMによる発表内容として確認したもので、独立した再現・実機検証ではない。学習データのannealing phase分は記事公開時点で準備中と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenEuroLLM公式発表記事および公式ブログ一覧。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "basal-omni-2.0-mini (preview): two-way reading and 0.811 on Werdykt"
genre: "article"
url: "https://basal.si5.pl/en/blog/basal-omni-2-0-mini/"
published: "2026-11-14"
flags: ["unverified"]
risk_notes: "掲載手順の実用性と再現性は独立確認していません。ベンチマーク値・性能・効果は記事著者の報告で、独立実測ではありません。対象は後日公開予定の最終版ではなく、記事で扱うプレビュー版です。"
type: "article"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ai_hakase_/status/2121742738320142819"]
fetched_at: "2026-12-16T15:41:53.615577+00:00"
---

# basal-omni-2.0-mini (preview): two-way reading and 0.811 on Werdykt

## テーマ

- basal-omni-2.0-mini-previewの概要、記事に記載された導入・サーバー起動・API呼び出し手順と制約。

## 著者の主張

- 著者は、このプレビュー版をGoogle Gemma 4 E4Bを基にしたテキスト専用の判定モデルと説明しています。入力された状態について型付きの質問に答え、許可された選択肢ごとの確率を返すとのことです。記事にはuvでの環境作成、PyTorchとbasalエンジンのインストール、basal-serveの起動、/v1/systemoneへのcurl例が掲載されています。Werdyktなどのスコアや性能値は著者による報告です。

## 裏取り・注意点

- 記事で確認できる制約として、プレビュー版であること、学習・評価がテキストのみであること、長い入力では双方向読み取りの範囲が限られること、bf16のみであること、重要な判断には人の確認が必要とされています。記事の記述では、導入手順はBasalエンジン2.8.1を指定し、記事概要は公開エンジン2.8.0に言及しています。記事に手順があることを根拠として採用していますが、手順の実用性・再現性や記載された性能値は独立確認していません。

対応言語: 記事はモデルをポーランド語・英語の判定タスクで説明し、Werdykt評価もPL + ENと記載。（出典: https://basal.si5.pl/en/blog/basal-omni-2-0-mini/）
日本語対応: 日本語対応は記事で確認できず、不明。評価として記載されている言語はポーランド語と英語。（出典: https://basal.si5.pl/en/blog/basal-omni-2-0-mini/）

## 出典

- 作者本人の公式ブログ記事: https://basal.si5.pl/en/blog/basal-omni-2-0-mini/

## 変更履歴

- 2026-12-16: 初回登録

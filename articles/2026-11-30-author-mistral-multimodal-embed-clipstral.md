---
name: "Mistral Multimodal Embed（Clipstral）"
genre: "article"
url: "https://mistral.ai/news/mistral-multimodal-embed/"
published: "2026-11-30"
flags: ["unverified"]
risk_notes: "投稿者が述べる量子化GGUFの容量、必要RAM、精度保持率、およびEmbeddingGemma 2との比較は、この記事の一次資料では確認できていない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/atomic_chat_hq/status/2127429541866225765"]
fetched_at: "2026-12-01T01:33:12.896665+00:00"
---

# Mistral Multimodal Embed（Clipstral）

## テーマ

- Mistral Multimodal Embed（Clipstral）は画像、動画、多言語テキストを共通の埋め込み空間に写像するオープンウェイトモデル。公式記事は、テキストや画像・動画を使った検索、ゼロショット分類、重複検出、データセット整理への利用を説明している。

## 著者の主張

- 記事では、モデル規模1.24B、埋め込み次元1024とし、画像をネイティブ解像度で扱い、動画は16フレームを入力として利用できると説明。XM3600の36言語キャプションによる画像・テキスト検索では全言語平均R@1が59.7、英語以外35言語の平均が59.7、英語が57.8と報告している。これらはMistralによる記事上のベンチマーク報告であり、独立した実測ではない。記事は重みと推論コードをApache 2.0ライセンスで公開するとしている。

## 裏取り・注意点

- 公式記事は単一のNVIDIA H100またはH200 GPUでの運用例を示している。投稿にある「0.5 GB RAMで実行」「569 MB Q3_K」「元モデルの精度97%を維持」「EmbeddingGemma 2より写真で誤りが1.5倍少ない」という量子化・比較の主張は、この記事からは確認できない。公式記事は多言語対応を述べ、36言語ベンチマークを報告するが、確認した記事本文には対応言語の一覧がなく、日本語対応を個別に特定できない。

対応言語: 多言語テキストを入力できる。公式記事はXM3600の画像・テキスト検索ベンチマークを36言語のキャプションで実施したと報告。個別の36言語名は記事本文で確認できず、日本語の対応可否は特定できない。（出典: https://mistral.ai/news/mistral-multimodal-embed/）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Mistral公式記事（2026-11-30公開）: https://mistral.ai/news/mistral-multimodal-embed/。記事からリンクされたモデル資料: https://docs.mistral.ai/models/mistral-multimodal-embed。

## 変更履歴

- 2026-12-04: 初回登録

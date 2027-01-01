---
name: "A prevention-repair framework for individual chicken tracking using adaptive detection selection and dynamic identity reconnection"
genre: "article"
url: "https://arxiv.org/abs/2612.32840"
published: "2026-12-20"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138852023994864081"]
fetched_at: "2027-01-01T04:45:56.726853+00:00"
---

# A prevention-repair framework for individual chicken tracking using adaptive detection selection and dynamic identity reconnection

## テーマ

- 個体別のニワトリ追跡で起きる重複検出による誤トラックと、検出漏れによる軌跡の分断を抑える追跡後処理フレームワーク。

## 著者の主張

- 著者は、関連付け前に適応的検出選択（ADS）で最近の検出から対象数を推定し、変位と信頼度を使って余分な検出枠を除く手法と、関連付け後に動的ID再接続（DIR）で非アクティブなトラックの終点距離から新しい軌跡断片を接続する手法を説明している。追跡器の関連付け規則は変更せず、群れの事前頭数や外観特徴を必要としないとしている。4種類の追跡パイプラインと、各15羽の未標識ニワトリを撮影した6本の俯瞰動画で評価し、著者の報告では24組すべてでIDF1が向上、平均IDF1は0.6728から0.8802へ上昇、観測されたID切替は1,018件から263件へ減少した。これは論文内の実験設定・結果に関する著者の報告であり、独立検証済みの性能を意味しない。

## 裏取り・注意点

- arXivの一次資料で論文タイトル、著者、公開日（2026-12-20）と改訂日（2026-12-28）、要旨に記載された手法・評価条件を確認。投稿者の告知と論文の題名は一致する。論文中の評価範囲を超える環境やデータでの有効性、実用性、再現性はここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび要旨: https://arxiv.org/abs/2612.32840

## 変更履歴

- 2027-01-01: 初回登録

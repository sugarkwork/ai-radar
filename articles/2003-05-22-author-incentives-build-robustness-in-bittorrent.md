---
name: "Incentives Build Robustness in BitTorrent"
genre: "article"
url: "https://bittorrent.org/bittorrentecon.pdf"
published: "2003-05-22"
flags: ["unverified"]
risk_notes: "投稿が言及する「2007年のSIGMETRICS研究」はこの指定PDFとは別資料であり、ここでは検証していない。投稿の「長期比率を要求しない」は仕様上の数値比率要件が書かれていないことに関する投稿者の解釈で、論文の明示的な結論とは区別する。アルゴリズム説明は原文資料に基づくが、現在の各クライアントでの実装・挙動は個別確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/joejossy_12/status/2131457126828802371"]
fetched_at: "2026-12-27T16:05:51.041330+00:00"
---

# Incentives Build Robustness in BitTorrent

## テーマ

- BitTorrentにおけるピア間のアップロード配分、choking/unchoking、ピース選択の設計とインセンティブ。

## 著者の主張

- 著者は、ピアが相互にデータを提供する仕組みとtit-for-tat風の配分によって、配信負荷を分散しつつ堅牢性と資源利用を高める設計を説明している。

## 裏取り・注意点

- 論文本文は、関心を示す相手のうちダウンロード速度が高い4ピアをunchokeすること、choking対象を10秒ごとに見直すこと、optimistic unchokeを30秒ごとに交代すること、完全なファイルを持つpeerはアップロード速度で相手を選ぶことを説明する。これらは論文に記載されたアルゴリズム説明であり、現行クライアント全体の実装を独立に測定した結果ではない。投稿中の長期比率に関する表現は投稿者の読みとして扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Bram Cohen, “Incentives Build Robustness in BitTorrent” (2003-05-22). 指定されたPDF本文を確認。choking手順の照合にはBitTorrent BEP 3も参照。

## 変更履歴

- 2026-12-27: 初回登録

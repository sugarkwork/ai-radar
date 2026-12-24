---
name: "Cluster Structure Predicts and Improves Transfer Across Graphs"
genre: "article"
url: "https://arxiv.org/abs/2612.39367"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "精度向上などの数値は論文著者による実験報告で、ここでは独立に再現・検証していない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/arnaudmercier/status/2136156840048152956"]
fetched_at: "2026-12-24T18:46:59.887645+00:00"
---

# Cluster Structure Predicts and Improves Transfer Across Graphs

## テーマ

- 学習時と異なるグラフへ転移するグラフ基盤モデルについて、ラベルなしで得た対象グラフのクラスタ構造を、クラスとの関係に応じて活用する方法を扱う。

## 著者の主張

- 著者は、クラスタをラベルシフト下のドメインとして扱い、クラスタ内のクラス事前分布でモデルの事後確率を再重み付けするCPIを提案している。論文の要旨では、GraphAnyを含むモデルでのfew-shot精度改善と、事前学習時に複数グラフで共有するprototype lossの重みを上げた実験結果を報告している。これらは著者の報告値である。

## 裏取り・注意点

- 手法の概要、理論的主張、実験条件の要約は論文本文に記載されている。論文はコードと結果へのリンクを案内しているが、本記事の記載だけから実装の再現性や報告結果の独立検証までは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文要旨・書誌情報。

## 変更履歴

- 2026-12-24: 初回登録

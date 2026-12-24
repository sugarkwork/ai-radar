---
name: "Temporal Rules and Model Explanations for Threat Hunting: A Comparative Study"
genre: "article"
url: "https://arxiv.org/abs/2612.38429"
published: "2026-12-23"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136144311544623138"]
fetched_at: "2026-12-24T18:15:47.859363+00:00"
---

# Temporal Rules and Model Explanations for Threat Hunting: A Comparative Study

## テーマ

- ネットワーク通信から学習したルールやモデル説明を、分析者が読んで実行できる脅威ハンティング用クエリとして比較する研究。

## 著者の主張

- PSI-Miner、RIPPER、浅い決定木、SHAPで説明する勾配ブースティング、Anchors、2段階ルールの全探索を比較。合成通信ではイベント順序を使える手法が埋め込まれた順序を回復し、ホスト単位の集約特徴だけを使う手法は回復できなかったと報告する。MAWI通信トレースでは、勾配ブースティングがホスト分類で最良、浅い決定木が実行可能クエリで最良だったと報告している。これらは論文内の実験結果であり、独立検証ではない。

## 裏取り・注意点

- 本文には、1秒単位の通信特徴量、学習・保留ホストの分割、イベント順序を壊す対照評価、ホスト単位とイベント単位の評価指標、および学習ルールをSQLへ変換する方法が記載されている。実験用データや評価条件の詳細も掲載。MAWILabのラベルは手動確認なしに生成されたものと本文に記載されているため、実ネットワークの攻撃実態を直接示す結果とは限らない。論文の実行可能性や一般化は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページと本文。arXiv上のv1は2026-12-23公開。

## 変更履歴

- 2026-12-24: 初回登録

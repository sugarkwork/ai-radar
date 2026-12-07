---
name: "WhiteMatter: All-to-All Cross-Layer Connections via KV Source Mixing"
genre: "article"
url: "https://arxiv.org/abs/2608.18486"
published: "2026-08-19"
flags: ["unverified"]
risk_notes: "著者らは最大約1.3Bパラメータの実験で性能やメモリ等の結果を報告しているが、独立した再現性や実用環境での効果は未確認。"
type: "article"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/ats/status/2129723749570068724"]
fetched_at: "2026-12-07T18:34:14.649851+00:00"
---

# WhiteMatter: All-to-All Cross-Layer Connections via KV Source Mixing

## テーマ

- Transformerの各層が過去トークンの同じ深さの表現だけを参照する制約を緩め、複数の層の表現を混ぜたKVチャネルを共有するWhiteMatterを提案する論文。

## 著者の主張

- 著者らは、WhiteMatterが各層から過去トークンの任意の深さの表現を利用できるようにし、KVキャッシュを小さくできると説明している。論文の実験では、フルサイズキャッシュで同じ学習トークン数の層数50%増の標準Transformerと同程度の性能、半分のKVキャッシュで最大約1.3Bパラメータまでの比較対象モデルを上回るheld-out perplexityを報告。約1.3Bモデルでは、標準Transformer相当のデコード速度、ピークデバイスメモリ39.4%減、高いprefillコストも報告している。これらは論文中の著者らの実験結果であり、独立実測ではない。

## 裏取り・注意点

- 論文の手法節には具体的な構成と処理手順がある。各トークン位置で全層の状態をルーターでk個のチャネルに混合し、KVへ射影してキャッシュする。各層は層番号をkで割った余りに対応するチャネルを読むため、k<Lならキャッシュ量は標準方式のk/Lとなる。並列学習・prefillでは、トークン位置を剰余でgグループに分け、グループを順に処理し、各グループ内は並列評価する。評価したグループのKVを更新して後続グループが参照できるようにし、因果マスクを保つ。論文の実験設定はQwen3ベース、g=8、ルーターストライドp=2等に限定され、学習データや計算条件も記載されている。独立再現や他の規模・環境への一般化は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Wenbo Zhang、Xiang Ren, “WhiteMatter: All-to-All Cross-Layer Connections via KV Source Mixing,” arXiv:2608.18486v2。arXiv掲載の論文本文および実験節を参照。

## 変更履歴

- 2026-12-07: 初回登録

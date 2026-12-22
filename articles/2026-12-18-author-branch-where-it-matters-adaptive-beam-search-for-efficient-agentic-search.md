---
name: "Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search"
genre: "article"
url: "https://arxiv.org/abs/2612.30423"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "Generate-to-Targetが標準beam searchと同等の性能を約0.2倍のトークンで達成する等の数値は論文著者らの実験報告であり、独立に再現・検証した結果ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135056585785315481"]
fetched_at: "2026-12-21T17:29:21.229188+00:00"
---

# Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search

## テーマ

- agentic searchで複数の探索経路を維持するbeam searchについて、候補の重複を抑えながら計算量を配分するAdaptive Beam Searchを扱う論文。

## 著者の主張

- 著者らは、候補を多様性基準に達するまで生成するGenerate-to-Targetが、評価実験で標準beam searchと同等の性能を約0.2倍のトークンで得たと報告している。また、最初の回答時に検証用の分岐を1つ追加する方式についても、Best-of-Nとの比較結果を報告している。これらは著者らの実験結果である。

## 裏取り・注意点

- 論文の手順では、各候補の行動をツールと引数で表し、同じツールを使う候補について引数の類似度からクラスタを作る。引数の文字3〜5-gramを4096次元にハッシュし、コサイン類似度0.78以上の候補を連結成分としてまとめる。Generate-to-Targetは各生存経路から1候補ずつラウンドごとにサンプルし、Vendi scoreが1.5以上になるか5ラウンドに達した時点で停止し、各クラスタから1候補を残す。論文には実験設定や他の変種も記載されている。ここに記した性能値は著者らの報告で、独立した実測・再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載論文（本文・要旨）。https://arxiv.org/abs/2612.30423

## 変更履歴

- 2026-12-22: 初回登録

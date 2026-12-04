---
name: "Neurons as an Interpretable Basis"
genre: "article"
url: "https://www.goodfire.com/research/neurons-as-an-interpretable-basis"
published: "2026-11-10"
flags: []
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2120247349331247462"]
fetched_at: "2026-11-30T10:36:42.814650+00:00"
---

# Neurons as an Interpretable Basis

## テーマ

- Goodfireの研究チームが、Qwen3.6-35B-A3BのMLPニューロンを計算単位として調べ、活性の疎性、回路内での機能、自然言語による説明可能性を分析した技術記事。ニューロンの活性を弱いものから除く実験、上流・下流ニューロンを追うサブ回路分析、説明文を用いた発火予測・シミュレーションなどを扱う。記事からインタラクティブなNeuron Atlasにも移動できる。

## 著者の主張

- 著者らは、各推論ステップでルーティングされたニューロン活性のうち絶対値が弱い92.2%を除いても、非推論ベンチマークでは元モデルに近い性能だったと報告する。また、SFT 91MトークンとRL 9Mトークンの追加調整で、複数の推論ベンチマークの性能を回復したと述べる。ニューロンの計算機能を短い自然言語で説明し、強い活性域での発火検出や挙動シミュレーションに利用できたとも報告している。

## 裏取り・注意点

- 数値と結論は記事の著者らによる実験報告であり、この確認では独立に再現していない。92.2%除去の条件は各トークンで選ばれた4,096個のルーティング対象ニューロン中、上位320個を残すもの。常時有効な共有エキスパートは除去対象外。弱い活性の除去だけでは推論時にループ等が生じ、追加調整後の結果と区別して読む必要がある。記事自身も、一部のニューロンには複数の機能があり、説明できない挙動が残ると述べる。Neuron AtlasはJavaScriptを必要とするため、今回その個別ページの内容は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Goodfireによる記事本文・公開日・実験条件・結果：https://www.goodfire.com/research/neurons-as-an-interpretable-basis 。記事のMarkdown版：https://www.goodfire.com/research/neurons-as-an-interpretable-basis/article.md 。Neuron Atlas：https://www.goodfire.com/research/public_neuron_atlas/all_labels 。

## 変更履歴

- 2026-12-04: 初回登録

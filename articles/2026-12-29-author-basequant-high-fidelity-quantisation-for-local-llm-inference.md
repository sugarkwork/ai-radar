---
name: "BaseQuant: High-Fidelity Quantisation for Local LLM Inference"
genre: "article"
url: "https://arxiv.org/abs/2612.45785"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "論文中の品質比較や改善率は著者らの報告で、独立実測として確認したものではない。手法の実用性・再現性も独立には確認していない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138332047919788034"]
fetched_at: "2026-12-30T21:27:18.619332+00:00"
---

# BaseQuant: High-Fidelity Quantisation for Local LLM Inference

## テーマ

- BaseQuantによるローカルLLM推論向けの量子化。

## 著者の主張

- 論文の要旨では、ファイルサイズに応じてテンソルごとに形式を選び、K-quantsとi-quants、重要度行列とGPTQによる丸め調整、配備時にモデルが見る分布に基づくキャリブレーションを組み合わせると説明している。著者らは7つのdenseおよびMoEモデル版を公開し、BaseRT向け.baseバンドルとllama.cpp向けGGUFを用意したと記載。また、公開モデルの参照量子化と比べKLダイバージェンスが低く、推奨Mediumサイズでは例示したモデルで15〜81%低いと報告している。これらの比較値は論文著者の主張。

## 裏取り・注意点

- arXivの論文ページで公開日と要旨を確認。論文自体が手法と主張の一次資料であり、手順を含むナレッジ記事として扱う。独立した再現や実機での動作確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.45785

## 変更履歴

- 2026-12-30: 初回登録

---
name: "Meta's Stem Fission ships four-stem separation and a vocal dereverb model under MIT"
genre: "article"
url: "https://genfeeds.com/en/news/meta-s-stem-fission-ships-four-stem-separation-and-a-vocal-dereverb-model-under-22213"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "品質・速度の数値はMeta側の説明または論文の著者らによる報告で、独立した再現結果ではない。記事本文を直接取得できず、一覧上の記載と一次資料を確認した。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113343852524012"]
fetched_at: "2027-01-01T22:37:47.619345+00:00"
---

# Meta's Stem Fission ships four-stem separation and a vocal dereverb model under MIT

## テーマ

- Metaの音楽音源分離モデルStem Fissionと、4ステム分離・ボーカルのリバーブ分離モデルの公開について。

## 著者の主張

- Gen Feedsは、Stem Fissionが曲をボーカル、ドラム、ベース、その他に分け、別モデルが分離済みボーカルからリバーブを分けると紹介している。性能や速度についての記事中の主張は、Meta側の報告として扱う。

## 裏取り・注意点

- MetaのREADMEでは、v1-Largeとv1-Smallが曲を4ステムに分け、dereverb-v1-Largeは分離済みボーカルを入力にする。README記載のv1-Smallの速度比較は約40倍。v1-Largeの「other」とdereverbモデルの「reverb」は、他のステムを差し引いた残差と説明されている。導入にはPython 3.11以降が必要で、GPUを強く推奨。WAVはそのまま扱え、FLAC・MP3にはTorchCodec用のシステムライブラリが必要。コードと重みはMITライセンスとREADMEに記載。論文はMUSDB18-HQで平均14.97 dB cSDRを報告しているが、これは論文著者らの評価値で独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://genfeeds.com/en/news/meta-s-stem-fission-ships-four-stem-separation-and-a-vocal-dereverb-model-under-22213
Meta公式README: https://github.com/facebookresearch/stem-fission
論文: https://arxiv.org/abs/2612.27694

## 変更履歴

- 2027-01-01: 初回登録

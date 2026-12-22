---
name: "Breaking the Lock-in: Diversifying Text-to-Image Generation via Representation Modulation"
genre: "article"
url: "https://arxiv.org/abs/2606.06813"
published: "2026-06-05"
flags: ["unverified"]
risk_notes: "論文に記載された手法と実験結果は著者らの報告。投稿記載のComfyUIノード1個、追加依存関係なし、MITライセンス、strength=0.30・tau=0.06、文字や手の描写への影響は論文本文では確認できず、記事記載と論文の設定も一致しない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134198991541981329"]
fetched_at: "2026-12-22T10:16:24.740744+00:00"
---

# Breaking the Lock-in: Diversifying Text-to-Image Generation via Representation Modulation

## テーマ

- 論文は、テキスト画像生成で同じプロンプトから似た構図が生じる現象に対し、生成初期のTransformer内部表現にあるDC成分（空間平均）を弱めるDAVEを提案する。

## 著者の主張

- 著者らは、生成初期にDC成分が異なる乱数seed間で揃い、構図の多様性を制限すると分析している。DAVEは学習済みモデルのTransformerブロック出力に介入し、対象時刻と対象ブロックで空間平均μを計算して、各トークン表現Hを H+(α−1)μ に置き換える。これによりDC成分をα倍にする。論文では介入条件を t<τ かつブロックℓ∈ℒ とし、再学習やサンプリング手順の変更を要しないと説明している。著者らの選定指針はτを生成過程の初期15〜20%程度、αを0.2〜0.5とするもの。実験設定はモデル別で、SD3/SD3.5ではτ=0.15・α=0.5・固定ブロック5、FLUX.1-devではτ=0.2・α=0.2・固定ブロック30、SANA1.5ではτ=0.2・α=0.2・固定ブロック13。著者らは評価したモデルで多様性指標の改善と画質・テキスト整合性の維持を報告している。

## 裏取り・注意点

- この掲載対象は論文記事。論文本文はComfyUIノードの導入手順ではなく、アルゴリズムとモデル別の実験設定を示す。X投稿のstrength=0.30、tau=0.06や、ノード数・依存関係・MITライセンス、文字や手の崩れに関する説明は論文本文から確認できない。適用先にはTransformerブロックと視覚トークン表現へのアクセスが必要で、対象モデルごとにブロック選択が異なる。実装の実用性や再現性を独立に確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文「Breaking the Lock-in: Diversifying Text-to-Image Generation via Representation Modulation」。公開日2026-06-05。

## 変更履歴

- 2026-12-22: 初回登録

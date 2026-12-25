---
name: "Initial Pre-Training Checkpoints for Marin “Mochi” 535B-A23B"
genre: "article"
url: "https://marin.community/blog/2026/11/17/marin-mochi-pretraining-checkpoints/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "記事は未検証（unverified）。実用性・再現性は独立確認していない。元投稿の「最終チェックポイントもmainにある」は公式モデルカードと相違する。確認時のmainは65Kの平均化チェックポイントで、最終262K版はstep-393491。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123416009478471722"]
fetched_at: "2026-12-25T03:10:56.164191+00:00"
---

# Initial Pre-Training Checkpoints for Marin “Mochi” 535B-A23B

## テーマ

- MarinのMoEモデルMochiの事前学習途中の重みを調べるための公開告知。57個のチェックポイントのうち10個は長文脈拡張段階に由来する。学習段階を比較する研究や追加学習の出発点として参照できる。

## 著者の主張

- David Hallは主学習段階の終了とチェックポイントの公開を報告している。18.2兆トークンにわたる学習図には4K、16K、65K、262Kの文脈長段階が示される。著者は一般的な事前学習ベンチマークの混入を発見し、比較評価の報告に影響すると説明している。公開物は指示調整や安全性の事後学習を受けておらず、そのままのアシスタント配備を想定していない。

## 裏取り・注意点

- 記事と公式モデルカードで57チェックポイントを確認。モデルカードによるとBF16重みのみで、optimizerとdata-loaderの状態は含まれず、完全な学習再開には不足する。記載された重みペイロードは約1.071 TB、193シャード。確認時のmainは65K平均化版、最終262K版はstep-393491。推論にはMarinのvLLM forkが必要で、262K版には追加の対応が必要。モデルカードはローダー対応だけでは数値的一致を保証しないと明記している。実機動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Marin掲載の転載記事（David Hall、2026-11-17）、Open Athenaの原記事、Open Athena公式Hugging Faceモデルカード。

## 変更履歴

- 2026-12-25: 初回登録

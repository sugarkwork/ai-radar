---
name: "Evidence of distillation in AI models' outputs"
genre: "article"
url: "https://epoch.ai/publications/evidence-of-distillation"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/CY160909/status/2134430524751925728"]
fetched_at: "2026-12-21T13:53:45.235317+00:00"
---

# Evidence of distillation in AI models' outputs

## テーマ

- Samuel Prieto、Vanessa Bates RamirezによるEpoch AIの研究記事。131のAIモデルの出力を法律・科学・小説・Pythonの4課題で比較し、学習データやモデル構造へのアクセスなしに出力の統計的な類似性を調べる方法を紹介する。

## 著者の主張

- 各モデルの出力を使って小規模な類似言語モデル（ALM）を学習し、他モデルの文章をどれだけ予測できるかを測定する。予測性能や文章の予測しやすさを補正し、公開時期も考慮して関係の可能性を検討する。著者らはKimi K3とGLM-5.3がClaude Fable 5に似ること、Mistral Large 4の文章が過去のKimiモデルに似ること、Inklingが文章課題でKimiに、Beam 1.0が法律・科学課題でDeepSeek-V4.1-Flashに似ることを報告している。

## 裏取り・注意点

- 公式記事と方法論の公式文書で、課題、ALMによる比較方法、補正の説明を確認した。類似性は蒸留の可能性を示す指標で、蒸留の実施、方向、能力移転の程度は確定できない。方向は公開日から推定しており、文章の類似性は能力の類似性を保証しない。投稿にある欧米モデルによる蒸留も確証として扱わない。著者の測定結果を紹介しており、独立再測定は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Epoch AI 原記事 https://epoch.ai/publications/evidence-of-distillation
方法論文書 https://epoch.ai/data/model-similarity-documentation
比較データ https://epoch.ai/data/model-similarity

## 変更履歴

- 2026-12-22: 初回登録

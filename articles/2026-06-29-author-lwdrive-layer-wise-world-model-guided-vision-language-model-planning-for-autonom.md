---
name: "LWDrive: Layer-Wise World-Model-Guided Vision-Language Model Planning for Autonomous Driving"
genre: "article"
url: "https://arxiv.org/abs/2606.29879"
published: "2026-06-29"
flags: ["unverified"]
risk_notes: "NAVSIMおよびNAVSIM-v2のスコアは論文著者による報告で、ここでは独立再現を確認していない。コードとモデルは論文ページ上で今後公開予定と記載されており、配布を確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/arnaudmercier/status/2138473727109083418"]
fetched_at: "2026-12-31T04:36:46.723488+00:00"
---

# LWDrive: Layer-Wise World-Model-Guided Vision-Language Model Planning for Autonomous Driving

## テーマ

- 自動運転計画で、Vision-Language Model（VLM）が出力する粗い軌道を、世界モデルに基づいて段階的に精緻化するLWDriveを扱う論文。

## 著者の主張

- 著者らは、将来フレーム生成による教師信号でVLMの予測的なシーン表現を促し、Foresight Cascade Planner（FCP）が複数層のVLM特徴、過去の時間状態、Action-Query表現、現在フレームの複数視点BEV特徴を統合して候補軌道を粗い段階から細かい段階へ精緻化すると説明する。スコアヘッドが候補を評価して最終軌道を選び、NAVSIMで92.0、NAVSIM-v2で89.6を得たと報告している。これらは著者による実験結果の記述である。

## 裏取り・注意点

- 論文ページの要旨と投稿履歴を確認した。手法とベンチマークスコアは論文著者の報告であり、独立した再現や実車での有効性はこの確認では検証していない。arXivページはコードとモデルを将来公開すると記載しているが、現在の配布先は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2606.29879

## 変更履歴

- 2026-12-31: 初回登録

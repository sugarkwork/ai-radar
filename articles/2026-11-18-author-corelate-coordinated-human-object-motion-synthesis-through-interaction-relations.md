---
name: "CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations"
genre: "3d-motion"
url: "https://arxiv.org/abs/2611.25166"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "論文の評価結果は著者らの報告であり、独立した再現・検証は確認していない。実用時の再現性も未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124382367997476894"]
fetched_at: "2026-12-26T20:48:28.539579+00:00"
---

# CoRelate: Coordinated Human-Object Motion Synthesis through Interaction Relations

## テーマ

- 人と物体が接触を保ちながら物体を目標位置へ動かすモーション生成。剛体およびドア・引き出しなどの関節付き物体を対象に、手と物体パーツの関係を明示して協調生成する CoRelate を提案している。

## 著者の主張

- 著者らの説明では、手と対象パーツ、パーツ基準の手首位置、参加区間を指定する関係を生成条件と評価基準に使う。生成中は関係のずれ、物体目標との差、現在の動きから人と物体の軌道をまとめて更新し、生成後には物体軌道などを保ちながら局所的な接触不良を補正する。論文は評価したベースラインに対し、物体目標の達成、接触F1、複合的な相互作用成功指標が改善したと報告している。

## 裏取り・注意点

- 論文本文が手法と評価の一次資料。改善の記述は著者らの実験報告であり、独立実測ではない。論文の手法・結果は確認したが、実装を動かした再現性や制作現場での有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文ページ（本文・要旨・投稿日）：https://arxiv.org/abs/2611.25166

## 変更履歴

- 2026-12-26: 初回登録

---
name: "SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video"
genre: "article"
url: "https://arxiv.org/pdf/2611.25340"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "論文中の手法と評価は著者らの報告。実用性・再現性は独立確認していない。論文ページではハーネス、エージェント指示、再利用ライブラリ、シーンを今後公開するとしており、今回それらの配布状況や利用条件は確認していない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NVIDIAAI/status/2138315188382343231"]
fetched_at: "2026-12-31T16:03:13.222594+00:00"
---

# SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video

## テーマ

- 単一の動画から、個別に編集できるメッシュオブジェクトを含むBlenderシーンを再構成するエージェント方式。

## 著者の主張

- 共有されたカメラ・深度・セグメンテーション推定を使い、シーン担当エージェントが全体を計画し、構成要素の担当エージェントがパラメーター付きBlenderプログラムを作成する。可視性と適合度に基づいて詳細度を選び、見えない領域は推定として補完する。組み立て後にプログラム検査と独立した見た目の比較を行い、採用されたプログラムや知見を別シーンに再利用する。著者らは100シーンで評価し、直接エージェント再構成や比較対象の動画から3Dへの手法に対する改善を報告している。

## 裏取り・注意点

- 論文の要旨とNVIDIAの研究ページで、Blenderシーンの構成、物体の分離・ラベル付け、新視点表示などの説明を確認。評価結果は著者らの報告であり、独立実測ではない。見えない面は推定を含み、再構成の正確さや再現性は別途確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2611.25340
NVIDIA研究ページ: https://research.nvidia.com/labs/rtr/project/sceneanything/

## 変更履歴

- 2026-12-31: 初回登録

---
name: "Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models"
genre: "article"
url: "https://arxiv.org/abs/2612.13701"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "実装コードはプロジェクトページで「Coming Soon」とされているため、手法の実用性・再現性は未確認。55件での比較結果は著者らの実験報告であり、独立検証ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130618477069430932"]
fetched_at: "2026-12-28T13:44:57.827405+00:00"
---

# Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models

## テーマ

- 複数人が共有する動画生成環境で、ある参加者が起こした物体の状態変化をデジタルツインに反映し、後続の別参加者の視点にも引き継ぐ手法。

## 著者の主張

- 著者らは、各チャンクで二人の一人称視点動画を共同生成し、生成フレームから物体ID・NOCS・深度を推定して既知の物体形状との対応を取り、物体姿勢を復元して共有ツインを更新すると説明している。更新後のツインのレンダリングを次のチャンクの条件に使う。著者らの報告では、遅れて変更を見る55ケースで、比較したベースラインより後続映像に変更が反映されやすかった。

## 裏取り・注意点

- 手法の流れと評価設定は論文本文で確認。プロジェクトページは約5秒単位のチャンク、幾何マップからの姿勢フィット、データ構築の概要を説明している。評価結果は著者らの報告で、独立実測ではない。公式プロジェクトページではコードは公開準備中とされており、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（方法・実験）: https://arxiv.org/html/2612.13701
プロジェクトページ（手法の概要・コード状況）: https://twin-in-the-loop.github.io/

## 変更履歴

- 2026-12-28: 初回登録

---
name: "SceneTether: Activity-Gated Value Anchoring for Long-Horizon Autoregressive Image Animation"
genre: "article"
url: "https://minar09.github.io/scenetether/"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "記事はCausal Forcing++での評価や1分・4分時点のPSNR改善を報告しているが、この登録では実機での再現や独立測定を確認していない。元投稿の「約1%遅い」という速度差は記事上で確認できない。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Machinedelusion/status/2125697785366274189"]
fetched_at: "2026-12-29T03:33:39.841946+00:00"
---

# SceneTether: Activity-Gated Value Anchoring for Long-Horizon Autoregressive Image Animation

## テーマ

- 長時間の画像アニメーションで、静止している背景の見た目を保ちながら、水・煙・炎など活動のある領域の動きを残すためのSceneTether手法。

## 著者の主張

- 記事の説明では、SceneTetherは学習不要で、凍結したCausal Forcing++バックボーン上で動作する。最初の1.5秒から空間的な活動マップを推定して固定し、attention read時に活動の低い領域の値を入力画像の同じ位置の値へブレンドする。活動の高い領域では直近の値を保つ。追加のdenoising評価はないと説明している。

## 裏取り・注意点

- 記事は固定カメラの自然シーン評価で、spatial Echo-Forcing portに対するsource-support PSNRの改善を1分時点で5.88 dB、4分時点で7.31 dBと報告している。これらは記事および著者らの評価として記載されており、独立実測ではない。元投稿の約1%の速度差は記事で確認できなかった。実用環境での再現性・速度は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- SceneTether公式プロジェクト記事。著者：Matiur Rahman Minar、Seunghun Oh、Ganghyeon Jeong、Unsang Park。関連論文として記事からarXiv:2611.28134へリンクされている。

## 変更履歴

- 2026-12-29: 初回登録

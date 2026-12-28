---
name: "StateFlow: Modeling Out-of-Sight State Evolution of Video World Model"
genre: "video-gen"
url: "https://arxiv.org/abs/2612.31529"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "実用性・再現性および著者らが報告する性能向上は独立に確認していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/crazyMLguy/status/2137063428028346411"]
fetched_at: "2026-12-28T00:23:07.389621+00:00"
---

# StateFlow: Modeling Out-of-Sight State Evolution of Video World Model

## テーマ

- 動画ワールドモデルが、カメラに映っていない間に進んだ世界の状態を、再び視界に入ったときに予測する課題を扱う。

## 著者の主張

- 著者らは、カメラ姿勢と時刻で履歴フレームを整理し、生成する動画チャンクごとに時空間のカバー範囲が広がるフレームを選ぶ Space-Time Aware Memory を提案している。また、無関係な動画クリップを挿入して視線が外れている状況を模擬する事前学習と、独自データセットでの微調整を組み合わせる二段階学習を説明し、ベンチマークで既存ベースラインを上回ったと報告している。

## 裏取り・注意点

- 手法と性能に関する記述は論文の説明および著者らの実験報告に基づく。性能向上、実用性、再現性は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv 論文ページ。公開日と要旨を確認。

## 変更履歴

- 2026-12-28: 初回登録

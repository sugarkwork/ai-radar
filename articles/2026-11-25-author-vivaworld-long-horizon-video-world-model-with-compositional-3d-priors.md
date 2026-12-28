---
name: "VivaWorld: Long-Horizon Video World Model with Compositional 3D Priors"
genre: "article"
url: "https://research.nvidia.com/labs/sil/projects/vivaworld/"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "手法と効果は著者らの説明・報告に基づく。独立した動作確認や再現性は未確認で、公式ページではコードは「Code Soon」とされている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130928001160303026"]
fetched_at: "2026-12-28T03:49:37.328297+00:00"
---

# VivaWorld: Long-Horizon Video World Model with Compositional 3D Priors

## テーマ

- 単一画像とカメラ軌道を条件に、幾何と視点の整合性を保つ長時間動画を生成するVivaWorldの研究・手法解説。

## 著者の主張

- 著者らの説明では、観測されたシーンを保持する再構成点群と、新しい視点から見える形状を補う生成テクスチャ付きメッシュを組み合わせる。メッシュを起点とした連結領域フィルタで不整合な浮遊成分を除き、シーン全体およびオブジェクト基準のカメラ情報を動画拡散モデルの制御アダプターへ入力する。生成フレームは後続チャンクの視覚条件更新にも使う。著者らは長時間のシーン探索、視点制御、3D再構成やロボット応用を示している。

## 裏取り・注意点

- 公式プロジェクトページとarXiv掲載の著者論文で、点群とメッシュの併用、フィルタ、カメラ埋め込み、制御アダプターの説明を確認。効果に関する記述は著者らの報告であり、独立実測ではない。実用性・再現性は未確認。公式ページには論文とデモへの案内があり、コードは「Code Soon」と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA公式プロジェクトページ: https://research.nvidia.com/labs/sil/projects/vivaworld/\narXiv論文（公開日・著者・要旨）: https://arxiv.org/abs/2611.33591

## 変更履歴

- 2026-12-28: 初回登録

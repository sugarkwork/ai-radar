---
name: "Trace and Pace: Controllable Pedestrian Animation via Guided Trajectory Diffusion"
genre: "3d-motion"
url: "https://research.nvidia.com/labs/toronto-ai/trace-pace/"
published: "2023-06-18"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2137639472410116553"]
fetched_at: "2026-12-29T03:48:52.935143+00:00"
---

# Trace and Pace: Controllable Pedestrian Animation via Guided Trajectory Diffusion

## テーマ

- TRACEによる歩行者の将来軌道生成とPACERによる物理シミュレーション上の全身アニメーション制御を組み合わせる研究。群衆、経路誘導、地形への対応を扱う。

## 著者の主張

- ページの説明によると、TRACEはシーンの周辺情報を局所的に参照しながら歩行者ごとの将来軌道を生成し、デノイジング各段階で目標に向けて出力を調整するテスト時ガイダンスを使う。目標ウェイポイント、速度、社会的グループなどを指定できる。PACERは多様な体形の物理シミュレーション上のヒューマノイドを高位プランナーの軌道に追従させ、2Dウェイポイントを受け取れる。両者を組み合わせたシステムは、シミュレーション結果に応じて頻繁に再計画する閉ループ構成として説明されている。著者らは、段差・斜面・不整地への対応や、衝突回避、群れ形成などの結果も報告している。

## 裏取り・注意点

- 掲載元は著者らのNVIDIAプロジェクトページで、CVPR 2023の研究として論文・補足資料・TRACEおよびPACERのコードへのリンクを案内している。上記の機能や結果はページ上の著者らの説明であり、この確認では独立した再現実験や実用環境での動作を確認していない。実装・再現性の条件はリンク先資料やコードで別途確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA研究プロジェクトページ（TRACE・PACERの手法、構成、著者らが示す結果、CVPR 2023表記）: https://research.nvidia.com/labs/toronto-ai/trace-pace/
NVIDIA出版情報（公開日 2023-06-18）: https://research.nvidia.com/publication/2023-06_trace-and-pace-controllable-pedestrian-animation-guided-trajectory-diffusion

## 変更履歴

- 2026-12-29: 初回登録

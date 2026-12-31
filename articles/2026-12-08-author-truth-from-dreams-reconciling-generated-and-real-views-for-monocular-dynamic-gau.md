---
name: "Truth from Dreams: Reconciling Generated and Real Views for Monocular Dynamic Gaussian Splatting"
genre: "3d-motion"
url: "https://arxiv.org/html/2612.12859v1"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "DyCheckおよびN3DVでの改善は著者らが論文中で報告した実験結果で、独立に再検証されたものではない。コードは論文受理後に公開予定と記載されている。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138636294104224038"]
fetched_at: "2026-12-31T19:24:52.763955+00:00"
---

# Truth from Dreams: Reconciling Generated and Real Views for Monocular Dynamic Gaussian Splatting

## テーマ

- 単眼の動的動画から、入力カメラとは異なる視点でも描画できる動的3D Gaussian Splatting表現を再構成する手法「Truth from Dreams」。

## 著者の主張

- 著者らは、入力視点から角度を制限した仮想カメラ列で新規視点動画を順次生成し、共有する4D点群を各生成段階の条件として更新する方法を提案している。入力動画と共可視な領域では入力側の色・深度を保持し、幾何信頼度とビュー間整合性を満たす生成画素を点群に追加する。最適化時には入力ビューだけで各Gaussianの不透明度を調整する学習可能な可視性を導入し、入力と生成ビューの食い違いを吸収するという。論文の実験ではDyCheckとN3DVで既存手法より改善し、特に入力から離れた視点で効果が大きかったと報告している。

## 裏取り・注意点

- 手法の構成と手順、およびベンチマーク評価の記述は論文本文で確認できる。数値結果は著者らの報告であり、独立実測ではない。論文にはコードを受理後に公開する予定との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Zijia Dai, Yongqi Mao, Zhishuo Liu, Wei Xu, Qifeng Chen, Laurent Kneip, Guotao Meng, “Truth from Dreams: Reconciling Generated and Real Views for Monocular Dynamic Gaussian Splatting,” arXiv:2612.12859v1.

## 変更履歴

- 2026-12-31: 初回登録

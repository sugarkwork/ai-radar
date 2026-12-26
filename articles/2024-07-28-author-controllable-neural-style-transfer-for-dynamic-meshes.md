---
name: "Controllable Neural Style Transfer for Dynamic Meshes"
genre: "article"
url: "https://studios.disneyresearch.com/2024/07/28/controllable-neural-style-transfer-for-dynamic-meshes/"
published: "2024-07-28"
flags: ["unverified"]
risk_notes: "記事と論文は手法・実験結果を説明しているが、一般利用者向けの実装配布や再現手順は確認できない。実用性と再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136779072621498851"]
fetched_at: "2026-12-26T21:01:48.794324+00:00"
---

# Controllable Neural Style Transfer for Dynamic Meshes

## テーマ

- 2Dのスタイル画像を3Dメッシュへ転写し、形状変形を含むスタイライズを行う研究。静的メッシュに加え、布や液体のシミュレーションなど動的メッシュを対象にしている。

## 著者の主張

- 著者らは、Gram行列ベースのスタイル損失をNeural Neighbor方式に置き換え、Laplace-Beltrami作用素に基づく再パラメータ化と粗密段階的な最適化を組み合わせたと説明している。ガイドベクトル場と複数方向に回転したスタイル画像を使った方向制御、フレーム間の変位を扱う時間的一貫性、体積変化を抑える正則化も提示している。記事と論文に記載された著者らの説明であり、独立した性能検証ではない。

## 裏取り・注意点

- 公式記事に論文と映像へのリンクがあり、論文本文ではPyTorchおよびPyTorch3Dの微分可能レンダラーを使用し、実験をNVIDIA RTX 3090上で行ったと記載されている。アニメーションメッシュはHoudiniで作成し、結果はMantraでレンダリングしたとある。これらは論文の実験条件であり、Blender用アドオンや配布済み実装の存在を示すものではない。手法の一般的な再現性や実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Disney Research Studios公式プロジェクト記事と、同記事からリンクされたSIGGRAPH 2024論文。

## 変更履歴

- 2026-12-26: 初回登録

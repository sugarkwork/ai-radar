---
name: "Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding"
genre: "article"
url: "https://arxiv.org/abs/2612.17323"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "unverified：論文に記載された実験結果・手法の再現性や実用上の性能は独立に確認していない。arXiv掲載時点でコードとチェックポイントは「will be publicly available」とされており、利用可能な配布物としては確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132890938712158707"]
fetched_at: "2026-12-26T07:53:20.623533+00:00"
---

# Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding

## テーマ

- 動画に関する空間質問へ、質問に関係する物体のフレーム別・方向付き3Dボックスを根拠として答える二段階方式。対象となる質問群には物体数、距離、サイズ、相対距離、方向が含まれる。

## 著者の主張

- 著者らは、推定カメラ姿勢を使って各フレームのボックスを共通座標系へ変換・統合し、動画と統合ボックスを入力する第2段階モデルに幾何計算の推論過程を学習させると説明している。論文の評価ではReVSIの64フレーム設定でrole-specific構成が67.4、shared構成が65.5、Qwen3.5-9Bのベースモデルが50.4と報告されている。これらは論文著者の報告値であり、独立測定ではない。

## 裏取り・注意点

- arXiv本文のMethodologyとExperimentsに、二段階推論、VGGTによるカメラ姿勢推定、学習設定、評価条件の記載がある。室内サイズや経路計画など5つのボックス対象質問群外の質問は、ボックスを使わず動画と質問から回答すると論文は説明する。コードとチェックポイントは公開予定との記述にとどまり、ページ上で配布物は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文: https://arxiv.org/html/2612.17323v1
arXiv概要・投稿日: https://arxiv.org/abs/2612.17323

## 変更履歴

- 2026-12-26: 初回登録

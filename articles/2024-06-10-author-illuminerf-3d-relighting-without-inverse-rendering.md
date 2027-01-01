---
name: "IllumiNeRF: 3D Relighting Without Inverse Rendering"
genre: "article"
url: "https://illuminerf.github.io/"
published: "2024-06-10"
flags: ["unverified"]
risk_notes: "プロジェクトページは手順とベンチマーク結果を説明する研究資料であり、一般利用者の環境での再現性・実用性は未確認。著者らは評価で競争力があり複数ベンチマークで最先端結果を得たと主張しているが、これは独立実測ではない。公式結果リポジトリは完全な実装コードを公開していないと記載している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2137783171525582943"]
fetched_at: "2027-01-01T03:34:45.016218+00:00"
---

# IllumiNeRF: 3D Relighting Without Inverse Rendering

## テーマ

- 既知のカメラ姿勢を持つ物体画像から、目標照明の下で新しい視点を描画できる3D表現を得る relightable view synthesis の研究。

## 著者の主張

- 著者らは、画像拡散モデルで入力画像を目標照明に合わせて個別に再照明し、その画像群をNeRFへ再構成する手法を提案。従来型の逆レンダリングで形状・材質・照明を同時に分離する方法より簡潔で、複数の再照明ベンチマークで競争力があり最先端結果を達成したと報告している。

## 裏取り・注意点

- プロジェクトページの手順では、(1)画像とカメラ姿勢からNeRFで3D形状を抽出、(2)形状と目標光から各入力視点のradiance cuesを作成、(3)Relighting Diffusion Modelで各画像を独立に再照明し複数候補をサンプル、(4)Latent NeRF最適化で再照明画像群を3D表現へ蒸留する。最終Latent NeRFの描画例も掲載されている。NeurIPS公式要旨は目標環境照明と推定形状を条件に画像拡散モデルで再照明し、その画像からNeRFを再構成する概要を確認できる。公式結果リポジトリは定量評価用コードと結果を提供する一方、完全な手法コードは非公開と説明している。手法の一般利用環境での再現性・実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [著者プロジェクトページ](https://illuminerf.github.io/)（手順、図、著者らの主張）
[NeurIPS 2024公式論文ページ](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4b1d9a1fbf7b2a93bea08e18792fe436-Abstract.html)（研究概要、公開日）
[著者らの評価結果リポジトリ](https://github.com/illuminerf/illuminerf_results)（公開範囲、評価コード・実行環境）

## 変更履歴

- 2027-01-01: 初回登録

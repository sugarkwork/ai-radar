---
name: "Depth Pro 2"
genre: "3d-motion"
url: "https://huggingface.co/apple/DepthPro2"
model: "apple/DepthPro2"
license: "other"
downloads: 0
likes: 693
created: "2026-11-03"
updated: "2026-11-20"
flags: ["unverified"]
risk_notes: "モデル重みのライセンスは非商用の科学研究・学術開発に限定。投稿の「free to download」は無償取得を示すが、商用利用可能という意味ではない。README記載の出力手順や効果は作者の説明で、独立した実機検証は未実施。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2123751964529807479"]
fetched_at: "2026-12-25T21:15:51Z"
---

# Depth Pro 2

## 出来ること

- Appleのモデルカードは、通常のカメラで撮影した単一写真・動画・ライブ映像から、入力解像度のまま各画素のメートル単位の深度を推定すると説明している。動画では複数フレームを共同処理し、フレーム間の一貫性を狙う。公式READMEには16-bitグレースケール深度PNGの出力と、Blenderでの読み込み時にNon-Colorとして扱う手順がある。

## 目的・背景

- 単眼深度推定で境界の鮮明さと時間的一貫性の両立を目指す研究モデル。Appleは評価指標で従来手法を上回ると報告しているが、これは作者側の説明であり、独立検証ではない。

## 収録ファイル

- 指定先はHugging Face上のApple公式モデルカード。モデルカードにはS/B/L/H+各サイズの別リポジトリが案内されており、指定先自体は重み本体ではなく説明・リンクを掲載するページ。実際のサイズ別重みは別リポジトリから取得する構成。

## 実行条件

- 公式READMEによるとLinuxまたはApple silicon Macで実行可能。NVIDIA GPU（CUDA）、Apple silicon GPU（MPS）、CPUのうち利用可能なデバイスで動作すると記載。既定のH+重みは初回に3.5 GBを取得し、ノートPC向けにS（97 MB）を選択可能。重みライセンスはApple Machine Learning Research Model Licenseで、非商用の科学研究・学術開発に限定される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、公式リポジトリを取得して`uv run depth-pro-2 predict -i 入力画像または動画 -o 出力先`を実行する。`--save-png16`を付けると16-bitグレースケール深度PNGを追加出力でき、BlenderではRawデータとして読み込んでNon-Colorに設定する。値は写真または動画の先頭フレームの深度範囲に合わせてスケールされるため、メートル単位の値が必要ならREADME記載の変換手順を参照する。

## 変更履歴

- 2026-12-25: 初回登録

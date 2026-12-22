---
name: "Text2Room: Extracting Textured 3D Meshes from 2D Text-to-Image Models"
genre: "article"
url: "https://lukashoel.github.io/text-to-room/"
published: "2023-03-21"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134227244977389769"]
fetched_at: "2026-12-21T23:54:01.706227+00:00"
---

# Text2Room: Extracting Textured 3D Meshes from 2D Text-to-Image Models

## テーマ

- Text2Roomの研究手法と、テキストから部屋規模のテクスチャ付き3Dメッシュを生成する工程。

## 著者の主張

- 著者らの説明では、各カメラ姿勢で現在のメッシュをレンダリングし、未観測領域をテキスト条件付きinpaintingで補完、深度推定・位置合わせを経て新しいメッシュ片を融合する。視点選択は二段階で、まず複数方向の軌道から部屋のレイアウトと家具を生成し、その後に残った穴を追加視点から補完する。

## 裏取り・注意点

- プロジェクトページの手法説明と、公式リポジトリREADMEのセットアップ・生成手順を照合。READMEにはPython 3.9のconda環境、PyTorch3D、IronDepthの重みの導入、`python generate_scene.py`による生成、軌道JSONでのプロンプト・カメラ軌道指定が記載されている。LinuxでのPyTorch 1.13.1、CUDA 11.7、PyTorch3D 0.7.2の例も示される。リポジトリのLICENSEはMIT。投稿にある「環境プロトタイピングに使える」という位置づけは投稿者の説明であり、独立した利用評価ではない。記事・READMEの記述に基づく情報で、実用性と再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らのプロジェクトページ: https://lukashoel.github.io/text-to-room/\n公式リポジトリREADME: https://github.com/lukasHoel/text2room/blob/main/README.md\n公式リポジトリLICENSE: https://github.com/lukasHoel/text2room/blob/main/LICENSE

## 変更履歴

- 2026-12-22: 初回登録

---
name: "TRELLIS.2-4B"
genre: "3d-motion"
url: "https://huggingface.co/microsoft/TRELLIS.2-4B"
model: "microsoft/TRELLIS.2-4B"
license: "mit"
downloads: 2741242
likes: 1712
created: "2025-12-01"
updated: "2025-12-27"
flags: ["unverified"]
risk_notes: "投稿にある「64GBメモリのMac / 24～32GB VRAMのPC」という推奨構成は公式READMEと一致しない。公式資料ではLinuxでテスト、NVIDIA GPUメモリ24GB以上、CUDA Toolkit（推奨12.4）、Python 3.8以上としている。Mac対応は公式資料で確認できない。生成メッシュには小さな穴やトポロジーの不連続が生じる場合がある。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ZhongRichard/status/2132015414552993867"]
fetched_at: "2026-12-27T05:36:27.590020+00:00"
---

# TRELLIS.2-4B

## 出来ること

- 単一画像から3Dアセット（メッシュとPBRマテリアル）を生成する4Bパラメータモデル。公式資料では、複雑なトポロジー、シャープな形状、Base Color・Roughness・Metallic・Opacityを含む表面属性を扱い、入力3Dメッシュと参照画像に基づくテクスチャ生成にも対応すると説明されている。GLB出力例も掲載されている。これらは公式資料の説明であり、独立した実機評価ではない。

## 目的・背景

- Microsoftが公開するTRELLIS.2モデルの重み配布ページ。投稿者は個人制作ワークステーション向けの候補として紹介し、写真から3Dモデルを作る用途を挙げている。公式資料上の用途は画像からの3D生成と、形状条件付きPBRテクスチャ生成。

## 収録ファイル

- Hugging FaceのモデルページにTRELLIS.2-4Bの重みが公開されている。実行コード、インストール手順、推論・GLB出力例は公式GitHub READMEに掲載。モデルページはMITライセンスを表示し、READMEもモデルとコードをMITとしている。依存パッケージには個別ライセンスがある。

## 実行条件

- 公式READMEではLinuxでテスト済み、NVIDIA GPUメモリ24GB以上が必要、検証GPUはA100/H100、CUDA Toolkitが必要（推奨12.4）、Python 3.8以上、Conda推奨とされる。投稿に記載されたMac構成は公式資料で確認できず、公式に示されたGPU要件とも一致しない。

対応言語: 画像入力による3D生成で、自然言語の入力・出力を主機能とするモデルではない。公式資料に自然言語対応言語の仕様は見当たらない。（出典: https://huggingface.co/microsoft/TRELLIS.2-4B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの最小例は、環境変数を設定してTRELLIS.2のパイプラインを読み込み、画像を入力して `pipeline.run(image)` を実行し、生成メッシュをO-Voxelの後処理でGLBに書き出す流れ。例では環境マップを使ったPBR表示動画も生成する。GLBは既定でOPAQUE出力となり、透明化には3Dソフト側でテクスチャのalphaをマテリアルのopacity/alpha入力へ接続する必要がある。

## 変更履歴

- 2026-12-27: 初回登録

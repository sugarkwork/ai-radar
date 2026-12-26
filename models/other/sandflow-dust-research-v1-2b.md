---
name: "Dust Research v1 2B"
genre: "other"
url: "https://huggingface.co/Sandflow/dust-research-v1-2b"
model: "Sandflow/dust-research-v1-2b"
license: "cc-by-nc-4.0"
downloads: 2632
likes: 35
created: "2026-12-01"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "GPU要件の「24 GB」は作者ページの記載だが、GPUの型番や環境別の実行条件は明記されていない。ベンチマーク値と生成機能の説明は作者による記載で、独立した実機検証は未確認。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132865287842344997"]
fetched_at: "2026-12-26T10:06:49.020284+00:00"
---

# Dust Research v1 2B

## 出来ること

- 作者のモデルカードによると、画像または文章を入力して、部品名や寸法を持つSand3D Pythonプログラムを生成する。入力例は単一写真、複数方向の写真、参照シート、メッシュの4方向画像、CAD部品の4方向画像、文章。生成プログラムはBlender上で実行してGLBに書き出す例が示されている。作者はハードサーフェス、植物・岩・地形などの有機物、CAD部品を対象として挙げ、人物・動物・クリーチャーは対象外としている。

## 目的・背景

- Dustは、完成メッシュではなく編集可能な3Dプログラムを出力し、寸法の変更によるバリエーション作成を可能にするという作者説明のモデル。

## 収録ファイル

- Hugging FaceのモデルリポジトリにあるSafetensors重み。ページ上のモデル情報はBF16、パラメータ数表示は3B。名称の「2B」とページ上のパラメータ数表示には差があるため、ここではモデル名と表示値を分けて記載。

## 実行条件

- 作者記載の目安はGPUメモリ24 GB。TransformersまたはvLLMでの利用例があり、生成したプログラムをBlenderで実行してGLBを書き出す例ではPython 3.13、bpy 5.2.5、Sand3D 1.7.0を指定している。画像入力は最大4枚。GPU型番や環境ごとの実行可否は未記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの指定形式に従い、systemメッセージに「You are a Sandflow 3D model.」を置き、userメッセージにJSONヘッダーと画像または文章を渡す。ヘッダー例は {"task":"generate","lang":"sand3d","version":"1.x.x","form":"parts","joints":false}。画像は最大4枚で、作者は白背景化と画像サイズ等の前処理例も掲載。出力プログラムをBlenderで実行しGLBを書き出すコード例もある。モデル出力コードを実行する際の安全な隔離方法はモデルカードの例に従って確認すること。

## 変更履歴

- 2026-12-26: 初回登録

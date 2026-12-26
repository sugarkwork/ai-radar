---
name: "Dust 4B"
genre: "3d-motion"
url: "https://huggingface.co/Sandflow/dust-research-v1-4b"
model: "Sandflow/dust-research-v1-4b"
license: "cc-by-nc-4.0"
downloads: 2628
likes: 30
created: "2026-12-04"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "3DCodeBench・CADBench・Sand3D-Benchの数値はモデルカード掲載値（greedy、各1回）で、独立した再測定ではありません。日本語を含む自然言語の対応範囲は明記されていません。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132865287842344997"]
fetched_at: "2026-12-26T10:06:49.063076+00:00"
---

# Dust 4B

## 出来ること

- 画像またはテキストの説明から、Sand3D形式の編集可能なPythonプログラムを生成する。モデルカードでは、ハードサーフェス、植物・岩・地形などの有機物、CAD部品が対象として説明され、人物・動物・クリーチャーは対象外とされている。出力コードを実行して3Dアセットを作成し、数値を変更して派生形状を作る使い方も案内されている。

## 目的・背景

- SandflowのDustシリーズの4Bモデル。カード記載の評価値は3DCodeBench 0.467、CADBench 0.694、Sand3D-Bench 0.663。いずれもF-Score@2%、greedyで各1回の結果として掲載されており、独立検証済みの性能値ではない。

## 収録ファイル

- モデル重みとモデルカードを配布。Safetensors形式、BF16、約5BパラメータとHugging Faceのモデルページに表示されている。重みのライセンスはCC BY-NC 4.0。

## 実行条件

- モデルカードは4B版のGPU目安を24 GBとしている。TransformersまたはvLLMでの利用例があり、vLLMの例ではモデルをロードして画像またはテキスト入力を与える。生成コードをGLBにする手順はPython 3.13、bpy 5.2.5、Sand3D v1.7.0を指定し、生成されたコードをサンドボックスで実行するよう記載。実際の環境での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの書式に従い、systemメッセージとJSONヘッダーを付けて入力する。ヘッダー例は `{"task":"generate","lang":"sand3d","version":"1.x.x","form":"parts","joints":false}`。入力はテキスト説明、単一画像、または最大4枚の画像。カードにはvLLMでの推論コードと、生成コードを実行してGLBを書き出す例がある。生成コードはモデル出力なので、実行時はサンドボックスを使うようカードが案内している。

## 変更履歴

- 2026-12-26: 初回登録

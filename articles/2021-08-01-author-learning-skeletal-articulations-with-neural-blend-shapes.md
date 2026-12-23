---
name: "Learning Skeletal Articulations with Neural Blend Shapes"
genre: "article"
url: "https://peizhuoli.github.io/neural-blend-shapes/"
published: "2021-08-01"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2135707005071618092"]
fetched_at: "2026-12-23T19:32:46.169773+00:00"
---

# Learning Skeletal Articulations with Neural Blend Shapes

## テーマ

- SIGGRAPH 2021の論文「Learning Skeletal Articulations with Neural Blend Shapes」のプロジェクトページ。事前に定めた骨格階層に合わせて3Dキャラクターのリギングとスキニングを推定し、関節回転に応じる補正形状（neural blend shapes）を使って関節付近の変形を扱う手法を紹介する。

## 著者の主張

- 著者らは、Tポーズのキャラクターメッシュと目標骨格の関節回転を入力として、envelope branchがリギング・スキニングと基本変形を推定し、residual deformation branchがメッシュから補正形状、関節回転からそのブレンド係数を推定すると説明している。学習では変形済み形状を観察する間接的な教師信号を使い、元のリギングやブレンドシェイプのパラメータを教師として与えない設計だという。関節付近の変形品質を改善し、任意のメッシュ接続を扱えること、未見キャラクターへの一般化を示したことは論文・プロジェクトページに記載された著者らの報告であり、ここで独立に実測した結果ではない。

投稿文は、肘・膝を曲げて形状を確認すること、同じ骨格階層のキャラクターに既存のモーションキャプチャを適用して確認すること、フレームごとのメッシュと骨格を比較することをチェック案として挙げている。これらは投稿者の提案として扱う。

## 裏取り・注意点

- 公式READMEの記載では、Ubuntu 18.04でテストされ、環境は`conda env create -f environment.yaml`と`conda activate neural-blend-shapes`で構成する。CPU版PyTorchを含む環境で、デモには別途事前学習済みモデルが必要。READMEの実行例は`python demo.py --pose_file=./eval_constant/sequences/greeting.npy --obj_path=./eval_constant/meshes/maynard.obj`で、OBJフレーム、BVH骨格、NumPy形式のスキニング重みを出力すると説明されている。FBX出力にはBlender 2.80以上が必要。独自メッシュは三角形化し、直立・正面向きに揃え、必要なら`--normalize=1`を指定する手順が記載されている。学習手順もREADMEに掲載されている。

公式ページとREADMEの説明を確認したが、この精査ではコードを実行していないため、現在の環境での動作や個別メッシュでの再現性は未確認。対応する自然言語機能は資料に記載されておらず、該当しない。READMEのライセンス欄はBSD 3-Clause形式で、同梱依存部分には別ライセンス記載もあるため、利用・再配布時は対象コードと依存物ごとに原文を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://peizhuoli.github.io/neural-blend-shapes/

公式リポジトリREADME（手順・要件）: https://github.com/PeizhuoLi/neural-blend-shapes

論文（手法・著者らの評価）: https://igl.ethz.ch/projects/neural-blend-shapes/neural-blend-shapes-li-et-al-2021-siggraph.pdf

## 変更履歴

- 2026-12-23: 初回登録

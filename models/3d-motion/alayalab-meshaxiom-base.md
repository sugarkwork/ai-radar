---
name: "MeshAxiom-Base"
genre: "3d-motion"
url: "https://huggingface.co/AlayaLab/MeshAxiom-Base"
model: "AlayaLab/MeshAxiom-Base"
license: "モデル重みは独立した公開ライセンスなし。Apache-2.0は作者のMeshAxiomコードのみ。重みに含まれる凍結DINOv3テンソルはDINOv3 Licenseの対象。"
downloads: 577
likes: 22
created: "2026-10-15"
updated: "2026-12-02"
flags: ["unverified"]
risk_notes: "モデル重みには独立した公開ライセンスがなく、Apache-2.0は作者のMeshAxiomコードにのみ適用される。重みに含まれる凍結DINOv3テンソルにはDINOv3 Licenseが適用される。商用利用や再配布の可否は、各条件を確認する必要がある。モデルカードの記載上、実行環境はLinux、Python 3.11または3.12、CUDA版PyTorch 2.7。実機での独立検証は未実施。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Maxdkhye/status/2131734295957897559"]
fetched_at: "2026-12-27T10:00:00+00:00"
---

# MeshAxiom-Base

## 出来ること

- 1枚の画像と目標面数を入力し、明示的な頂点と三角形を持つメッシュを生成する。公式モデルカードの例では4,000面を指定し、GLBとOBJ等を出力する。

## 目的・背景

- 生成段階で面数を指定できる画像からメッシュへのモデル。作者らは、メッシュをエージェントが検査・編集・再利用しやすくする目的を説明している。論文では未学習のUEアセット500件での面数や生成時間、エージェント作業の比較結果を報告しているが、これらは著者らの実験報告であり、独立した再現確認はしていない。

## 収録ファイル

- Hugging Face上にモデル重み、README.md、LICENSE.md、チェックサム・重みマニフェスト等を掲載。モデルカードはVertex、Topology、VAEのチェックポイントを案内している。

## 実行条件

- 公式モデルカード記載の条件はLinux、Python 3.11または3.12、CUDA版PyTorch 2.7。依存機能を含めたインストール例は `python -m pip install -e '.[geometry,hub,background,postprocess]'`。GPUメモリ等の必要量は確認したモデルカードの記載範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、MeshAxiomリポジトリを取得して依存関係をインストールし、`MeshAxiomPipeline.from_pretrained("AlayaLab/MeshAxiom-Base")` でモデルを読み込む。`generate` に画像パス、出力先、`face_budget=4000`、背景設定を渡して生成する。出力GLBはglTFのY-up、同じディレクトリのOBJはZ-upと説明されている。

## 変更履歴

- 2026-12-27: 初回登録

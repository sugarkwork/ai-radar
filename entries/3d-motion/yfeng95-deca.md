---
name: "DECA: Detailed Expression Capture and Animation"
genre: "3d-motion"
url: "https://github.com/yfeng95/DECA"
repo: "yfeng95/DECA"
license: "unknown"
stars: 2569
language: "Python"
created: "2020-04-08"
updated: "2023-07-23"
forks: 497
open_issues: 167
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23507
archived: false
flags: ["unverified"]
risk_notes: "コードとモデルは非商用の科学研究目的に限定されるとREADMEに記載。具体的な条件はLICENSEで確認が必要。README記載の機能・精度評価は作者の説明であり、独立検証は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/oimatrixioYT/status/2138272498718228634"]
fetched_at: "2027-01-01T12:49:01.023949+00:00"
---

# DECA: Detailed Expression Capture and Animation

## 出来ること

- 単一の入力画像から頭部姿勢、形状、詳細な顔形状、照明情報を再構成し、得られた3D頭部モデルをアニメーションできます。READMEには、別画像から表情を転送するデモと、しわ変形を伴うアニメーション機能が記載されています。OBJ出力では入力画像から抽出したテクスチャを含められます。機能・品質の説明は作者による記載です。

## 目的・背景

- 野外など制約のない顔画像から、詳細でアニメーション可能な3D顔モデルを得るための公式PyTorch実装です。READMEはNoW Challengeでの形状再構成評価について、従来の最先端手法より平均誤差が9%低いと報告しています。評価条件の詳細はREADMEが案内する論文を参照する必要があり、この候補では独立確認していません。

## 依存関係

- README記載の要件はPython 3.7、NumPy、scikit-image、SciPy、OpenCV、PyTorch 1.6以上、PyTorch3Dです。顔検出用のface-alignmentは任意です。可視化用ラスタライザーのJIT拡張でコンパイルエラーが起きる場合、PyTorch3Dを導入して実行時に `--rasterizer_type=pytorch3d` を指定する方法が記載されています。

## 実行条件

- READMEでは `requirements.txt` による依存導入、または `install_conda.sh` を使う環境構築を案内しています。実行には `fetch_data.sh` で準備するデータが必要です。再構成デモは `python demos/demo_reconstruct.py -i TestSamples/examples --saveDepth True --saveObj True`、表情転送デモは `python demos/demo_transfer.py` です。完全なテクスチャには `--useTex True` が必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリを取得して `requirements.txt` または `install_conda.sh` で環境を準備し、`bash fetch_data.sh` を実行します。次に `python demos/demo_reconstruct.py -i TestSamples/examples --saveDepth True --saveObj True` で再構成とOBJ出力を試せます。表情転送は `python demos/demo_transfer.py` で実行します。READMEが示す配布データやモデルの入手条件、およびコード・モデルの利用条件を確認してください。

## 変更履歴

- 2027-01-01: 初回登録

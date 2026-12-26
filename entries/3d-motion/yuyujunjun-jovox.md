---
name: "JoVox"
genre: "3d-motion"
url: "https://github.com/yuyujunjun/JoVox"
flags: ["unverified"]
risk_notes: "READMEに記載された性能・精度の数値は作者側の報告で、独立実測ではない。公開手順にはLinux、NVIDIA GPU、CUDA 12.4などが必要で、前処理・メッシュ化では追加モデルも使う。依存モデルの利用条件は各配布元で確認が必要。"
repo: "yuyujunjun/JoVox"
stars: 74
forks: 3
open_issues: 0
size_kb: 2495
language: "Python"
created: "2026-11-03"
updated: "2026-11-18"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 28
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132785238363312597"]
fetched_at: "2026-12-26T10:26:05.172079+00:00"
---

# JoVox

## 出来ること

- READMEによると、画像1枚から4³・16³・64³の階層ボクセル構造を同時に生成し、画像の背景除去、構造生成、TRELLIS.2第2段階によるメッシュ化を行う。出力メッシュ形式はPLY。

## 目的・背景

- 階層ボクセルの各レベルを別々に生成する方式に対し、単一モデルで階層分布をまとめて生成する軽量化を目的とする。READMEはTRELLIS.2と同じbackboneでの学習スループット、forward passのFLOPs、学習GPU数、およびToys4K 1,000件でのChamfer distanceを報告している。これらはREADME上の作者報告であり、独立検証済みとは確認できない。

## 依存関係

- README記載の環境はPython 3.10、PyTorch 2.6.0、CUDA Toolkit 12.4、Conda、Linux、NVIDIA GPU。TRELLIS.2を指定コミットで配置し、flash-attn、nvdiffrast、CuMesh、FlexGEMM、o-voxel-gpu、PyTorch3DなどのCUDA拡張をインストールする。画像からメッシュまでの全工程ではDINOv3、TRELLIS.2-4B、RMBG-2.0を使用し、評価ではLPIPSとDINOv2も使用する。

## 実行条件

- READMEではA100でテストしたと記載。モデル重みと必要な依存モデルを用意し、画像をprep、voxel、meshの順に処理する。入力画像はPNG、JPG、JPEG、WebP。各段階のコマンド例と出力先は公式READMEを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、JoVox-64と依存モデルを取得し、画像フォルダーに対して `python scripts/img2mesh.py --stage prep --model <model> --in_dir <images> --out <out>`、続いて `--stage voxel`、`--stage mesh` を実行する。出力は `<out>/mesh/` に画像ごとのPLYとして保存される。

## 変更履歴

- 2026-12-26: 初回登録

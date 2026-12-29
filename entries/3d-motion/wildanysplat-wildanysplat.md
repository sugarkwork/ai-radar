---
name: "WildAnySplat"
genre: "3d-motion"
url: "https://github.com/wildanysplat/WildAnySplat"
repo: "wildanysplat/WildAnySplat"
license: "unknown"
stars: 39
language: "Python"
created: "2026-11-01"
updated: "2026-11-01"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 82
archived: false
flags: ["unverified"]
risk_notes: "READMEは「transient objects」への頑健性を説明しているが、入力中の人物を必ず除去する機能とは確認できない。元投稿の「people walking throughをマスク」「照明を均す」という説明はREADMEの記載と一致する機能として確認できず、ここでは採用していない。実用上の品質は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Machinedelusion/status/2125676645843648543"]
fetched_at: "2026-12-29T03:02:06.778459+00:00"
---

# WildAnySplat

## 出来ること

- 未校正の複数視点画像または動画から、3D Gaussianとカメラパラメータを推論する。入力視点のレンダー、比較画像、補間したRGB・深度のnovel-view synthesis動画を生成し、Gaussian PLYおよびRGB点群PLYを書き出す。READMEでは、人物などの一時物体や照明差がある環境を対象とする手法と説明されているが、人物を必ずマスクする機能や照明を均す処理は確認できない。

## 目的・背景

- 現実環境で撮影した画像では、一時物体、照明差、カメラ依存の見え方が再構成を難しくする。READMEによると、このリポジトリはteacher–student学習により、こうした変動下で一貫した形状と色を推定する手法の推論用実装を提供する。学習コードは含まれない。

## 依存関係

- Python 3.10以上、CUDA対応PyTorch・torchvision、同一PyTorch/CUDA構成に合わせたtorch-scatter、requirements.txt、および別途導入するVGGT-Omegaが必要。推論リリースはgsplat==1.4.0を使用する。VGGT-Omegaのインストール条件とライセンス要件も確認するようREADMEに記載されている。

## 実行条件

- README記載の要件はLinux、NVIDIA GPUとCUDA、十分なVRAM。必要VRAMは入力視点数に依存する。入力は同一シーンの2視点以上が推奨され、画像は自然順に並べてサンプリングされ、448×448にリサイズ・中央クロップされる。公開Hugging Faceモデルは認証不要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、リポジトリをcloneしPython 3.10のconda環境を作成する。CUDA構成に合うPyTorch・torchvisionとtorch-scatterを導入後、requirements.txtおよびVGGT-Omegaをインストールする。画像フォルダなら `python demo.py --images /path/to/scene/images --hf-repo richardoshaw/WildAnySplat --num-views 12 --output outputs/scene`、動画なら `--video /path/to/scene.mp4` に置き換えて実行する。初回はチェックポイントと設定をHugging Faceから自動取得する。

## 変更履歴

- 2026-12-29: 初回登録

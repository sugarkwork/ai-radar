---
name: "Neural Deformable Optimizer (NeDO)"
genre: "3d-motion"
url: "https://github.com/zhojyu/nedo"
flags: ["unverified"]
risk_notes: "投稿が述べるHoudiniノード、Windows対応、RTX 3090 Tiで約100msという性能は添付READMEでは確認できない。学習済み重みの非商用・研究用制限も添付READMEでは確認できず、重みと学習データの利用条件は別途確認が必要。"
repo: "zhojyu/nedo"
stars: 2519
forks: 274
open_issues: 7
size_kb: 1606
language: "Python"
created: "2026-11-27"
updated: "2026-12-14"
archived: false
license: "Apache-2.0"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134465069635506352"]
fetched_at: "2026-12-21T12:07:35.466003+00:00"
---

# Neural Deformable Optimizer (NeDO)

## 出来ること

- NeDOの独立実装。READMEには衣服の多層シミュレーション、布の変形、柔らかい立体の変形例があり、推論結果を動画やアニメーション付きBlenderシーンとして出力する手順がある。Newtonへの統合と剛体・関節への実験的対応は別PRで進行中と作者は説明している。

## 目的・背景

- 作者は自己教師あり学習で変形を扱うソルバーを構築し、衣服と立体の変形例を公開している。添付READMEにHoudiniノードの説明はない。

## 依存関係

- 環境構築にはenvironment.ymlとCondaを使用。動画レンダリングには任意でpyvistaとimageio-ffmpeg、Blender出力にはBlenderを使用する。学習にはHOOD、ContourCraft、VTO-Dataset、SMPLのデータが必要。

## 実行条件

- 作者のテスト環境はLinuxとNVIDIA GPU（CUDA 12）。作者による学習テストではRTX 4090 1台で約9〜10GBのGPUメモリを使用。Windows対応は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従ってConda環境を作成し、例のアーカイブをnedo/と同じ階層に展開する。リポジトリ内で以下を実行する手順が示されている。
```bash
conda env create -f environment.yml
conda activate nedo
python -m pip install pyvista imageio-ffmpeg
python infer.py --config examples/configs/two-layers.yaml --weights checkpoints/2026-12-05.pt --output outputs/two-layers
python render.py outputs/two-layers
```
Blender出力は `blender -b -P render_blender.py -- outputs/two-layers`。生成されたblendファイルの隣にrollout_cache/を保持する。

## 変更履歴

- 2026-12-22: 初回登録

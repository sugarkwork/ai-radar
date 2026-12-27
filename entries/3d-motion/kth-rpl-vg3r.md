---
name: "VG3R"
genre: "3d-motion"
url: "https://github.com/KTH-RPL/VG3R"
repo: "KTH-RPL/VG3R"
license: "MIT"
stars: 35
language: "Python"
created: "2026-11-20"
updated: "2026-11-24"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 118678
archived: false
flags: ["unverified"]
risk_notes: "推定精度や実用上の再現性は独立に確認していない。READMEの性能値は論文記載値として紹介されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131682979994845343"]
fetched_at: "2026-12-27T11:01:03.886469+00:00"
---

# VG3R

## 出来ること

- 入力動画から深度、各フレームのカメラ姿勢・内部パラメータを推定し、点群やカメラ情報を出力する。推論は反復的なdenoisingを行わないfeed-forward方式とREADMEは説明している。37フレームを一度に処理し、長い動画は重複する窓に分割して処理する。

## 目的・背景

- Wan2.1-T2V-1.3Bの動画生成DiTを基盤に、DVD由来のLoRAと深度・カメラ推定用ヘッドを組み合わせ、動画生成モデルを3D再構成に利用する研究実装。ClipShiftはクリップ単位の逆深度シフトを推定し、LayerTapはDiTの最終・中間トークンからカメラを推定するとREADMEに記載。

## 依存関係

- README記載の主要構成はPython 3.11、CUDA対応PyTorch 2.11.0、torchvision 0.26.0。デモとGLB出力は任意のdemo依存関係としてインストールする。GPUはbfloat16対応が必要。モデル重みとしてVG3R、Wan2.1-T2V-1.3B、DVDの重みを別途取得する手順がある。

## 実行条件

- CUDA対応GPUが必要で、論文の結果はNVIDIA GH200で計算したとREADMEに記載。入力動画はフレームを約288×512にアスペクト比を保ってリサイズし、辺を16の倍数にする。コマンドラインまたはGradioデモで動画を処理し、PLY点群、カメラJSON、深度NPZ/MP4、GLBを出力できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いリポジトリをcloneし、Python 3.11のconda環境を作成。CUDA版PyTorchとパッケージを導入し、必要な重みをREADME記載の配布元から取得する。`python demo.py --video my_video.mp4 --stride 2 --max-frames 200`で推論を実行する。出力先を指定しない場合はREADME記載の既定値に従う。

## 変更履歴

- 2026-12-27: 初回登録

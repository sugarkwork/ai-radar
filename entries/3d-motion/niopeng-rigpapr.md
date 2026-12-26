---
name: "RigPAPR"
genre: "3d-motion"
url: "https://github.com/niopeng/RigPAPR"
repo: "niopeng/RigPAPR"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-09-25"
updated: "2026-11-18"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 37290
archived: false
flags: ["unverified"]
risk_notes: "T-Rex以外の入力では、メッシュ化にOffsetOPT、オートリグにPuppeteer、深度推定にDepth Anything 3、2D追跡にCoTracker 3が必要です。READMEによるとCoTracker 3は非商用ライセンス、OffsetOPTにはライセンスファイルがありません。README記載の環境はLinux、NVIDIA GPU、Python 3.9、PyTorch 2.4.1、CUDA 12.4です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132207923988504754"]
fetched_at: "2026-12-26T22:59:52.655750+00:00"
---

# RigPAPR

## 出来ること

- 静的なPAPR点群の再構成と、固定カメラで撮影またはI2Vモデルで生成した動作動画から、スケルトンとスキニングを持つ再ポーズ可能な3Dアセットを推定します。READMEによると、動画と相対単眼深度で各フレームの関節回転を推定し、続いて2D点追跡を使ってスキニングウェイトとポーズ補正を調整します。推定後は新しい視点からレンダリングし、新しいポーズを適用できます。READMEはこれらの機能を説明していますが、独立した性能評価はここでは確認していません。

## 目的・背景

- PAPRの点群表現では、点ごとに形状を保持せず、変形点の位置から画素を再構成します。RigPAPRは、メッシュをオートリグと初期スキニングウェイトの取得にだけ使い、ウェイトを点群へ移した後はアニメーション処理からメッシュを外す設計です。READMEは、関節部で表面が自然に再形成されると説明しています。

## 依存関係

- 公式README記載の外部ツールは、点群のメッシュ化にOffsetOPT、メッシュのオートリグにPuppeteer、単眼深度にDepth Anything 3、2D点追跡にCoTracker 3です。T-Rexデモにはこれらの前処理済み入力が含まれ、Quick startでは外部ツールなしで最適化とレンダリングを実行できます。

## 実行条件

- README記載のテスト環境はLinux、NVIDIA GPU、Python 3.9、PyTorch 2.4.1、CUDA 12.4です。CUDA拡張のビルドにはnvccが必要です。環境はenvironment.ymlから作成し、tiny-cuda-nnとPyTorch3D v0.7.8をインストールします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのGoogle DriveリンクからT-Rexデータ（40 MB）を取得して`data/`へ展開します。
2. `bash scripts/run_trex.sh`を実行し、Phase 1とPhase 2を実行します。
3. 必要ならREADME記載の`python render.py`コマンドで推定結果をレンダリングします。

独自データでは、Blender形式のNeRF-synthetic複数視点画像からPAPRを学習し、点群をメッシュ化してリグを転送します。固定カメラ動画、前景マスク、深度、2D追跡を準備した後、最適化を実行します。詳細なコマンドと入力条件は公式READMEを参照してください。

## 変更履歴

- 2026-12-26: 初回登録

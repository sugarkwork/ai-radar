---
name: "Make-It-Animatable"
genre: "3d-motion"
url: "https://github.com/jasongzy/Make-It-Animatable"
repo: "jasongzy/Make-It-Animatable"
license: "MIT"
stars: 498
language: "Python"
created: "2024-11-25"
updated: "2026-11-25"
forks: 36
open_issues: 6
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 108470
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順や機能は独立に検証していません。MIA v2はREADMEによるとメッシュ入力のみ対応です。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2128836737036329216"]
fetched_at: "2026-12-06T06:37:29.584037+00:00"
---

# Make-It-Animatable

## 出来ること

- READMEでは、3Dキャラクターのメッシュから関節、スキニングウェイト、ポーズを予測し、アニメーション可能なキャラクターを作成する枠組みとして説明されています。v2はHunyuan3D 2.1 ShapeVAEを基盤とし、メッシュ入力のみ対応すると記載されています。

## 目的・背景

- プロジェクトのREADMEは、アニメーション対応3Dキャラクターを作成する効率的なフレームワークとして紹介しています。学習時にはBlenderのbpy APIを使ってキャラクターと動作を組み合わせ、サンプルフレームから学習データを作る手順も説明されています。

## 依存関係

- READMEの導入手順では、Conda環境にPython 3.11を用意し、requirements.txtから依存パッケージをインストールします。学習時のオンラインデータ生成にはBlenderが使われます。デモ用にはFBX2glTFのLinux x64バイナリを取得する手順も記載されています。

## 実行条件

- READMEでは、推論デモを `python app.py` で起動する手順が示されています。学習は `bash train.sh` で実行します。学習用ハイパーパラメータはA100 80G GPU向けで、VRAM使用量を減らすにはbatch_sizeとsample_framesを下げるよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：リポジトリをrecursive cloneし、Python 3.11のConda環境を作成して有効化、`pip install -r requirements.txt` を実行します。デモにはREADMEの指定する事前学習モデルとサンプルデータを取得し、FBX2glTFを `util/FBX2glTF` に配置して実行権限を付与した後、`python app.py` を起動します。

## 変更履歴

- 2026-12-06: 初回登録

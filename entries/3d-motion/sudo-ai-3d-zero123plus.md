---
name: "Zero123++"
genre: "3d-motion"
url: "https://github.com/SUDO-AI-3D/zero123plus"
flags: ["unverified"]
risk_notes: "コードはApache 2.0、モデル重みはCC-BY-NC 4.0。READMEでは商用製品パイプラインへのモデル利用を制限している。掲載コード例はv1.1を指定しており、v1.2の設定との区別が必要。"
repo: "SUDO-AI-3D/zero123plus"
stars: 2112
forks: 149
open_issues: 28
size_kb: 2498
language: "Python"
created: "2023-10-16"
updated: "2024-02-23"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133940368333058538"]
fetched_at: "2026-12-23T10:00:28.820169+00:00"
---

# Zero123++

## 出来ること

- 単一の物体画像から、固定されたカメラ姿勢の多視点画像を生成する。v1.2の方位角は入力視点に対して30、90、150、210、270、330度、仰角は20度と−10度を交互に使用し、画角は30度。別途ControlNetで視点空間の法線画像を生成できる。

## 目的・背景

- 3D生成向けに、物体サイズを正規化した多視点画像を得るための拡散モデル。READMEではv1.2が入力の画角や切り抜きの変化に対応しやすくなったと説明している。出力は3Dモデルそのものではない。

## 依存関係

- torch（2.0以上推奨）、diffusers（0.20.2推奨）、transformers。torch 1.xではxformersを推奨。背景除去には任意でrembgを使用できる。

## 実行条件

- READMEの基本例はCUDA GPU、float16を使用し、約5GBのVRAMが必要とされる。入力は正方形で320×320以上推奨。深度ControlNetの例は約5.7GB。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨依存関係を用意し、examples/img_to_mv.pyまたはREADMEのDiffusionPipeline.from_pretrained例を参照する。掲載例ではv1.1とカスタムパイプラインを読み込み、EulerAncestralDiscreteSchedulerを設定してCUDAへ移動する。正方形画像を渡し、生成結果をoutput.pngに保存する。v1.2の法線生成はexamples/normal_gen.pyを参照する。

## 変更履歴

- 2026-12-23: 初回登録

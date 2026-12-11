---
name: "Hunyuan3D-2.1"
genre: "image-gen"
url: "https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1"
repo: "Tencent-Hunyuan/Hunyuan3D-2.1"
license: "unknown"
stars: 4710
language: "Python"
created: "2025-06-13"
updated: "2025-10-17"
forks: 682
open_issues: 168
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 152296
archived: false
flags: ["unverified"]
risk_notes: "ライセンスの値はGitHub APIでunknown。READMEの依存関係、実行条件、手順は掲載内容に基づくもので、ここでは実機での動作を確認していない。READMEの性能評価は作者による報告。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/thegreatest_sv/status/2121262560775483695"]
fetched_at: "2026-12-11T19:31:46.763700+00:00"
---

# Hunyuan3D-2.1

## 出来ること

- 画像を入力して3D形状を生成し、別のパイプラインでテクスチャを合成する。READMEはテクスチャ生成をPBRと説明している。

## 目的・背景

- 作者は、形状生成とPBRテクスチャ合成を組み合わせた3Dアセット作成システムとして紹介している。READMEには評価結果も掲載されているが、評価条件の詳細はここでは確認できない。

## 依存関係

- README記載の環境はPython 3.10、PyTorch 2.5.1+cu124。PyTorch関連パッケージ、requirements.txt記載の依存、custom_rasterizerのインストール、DifferentiableRendererのコンパイル、Real-ESRGANの重みファイルを使う。

## 実行条件

- READMEはmacOS、Windows、Linuxに対応すると記載。形状生成に10 GB VRAM、テクスチャ生成に21 GB、両方に合計29 GBが必要との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの導入手順に従い、PyTorch 2.5.1+cu124とrequirements.txt記載の依存をインストールし、custom_rasterizerをインストール、DifferentiableRendererをコンパイルしてReal-ESRGANの重みを配置する。Python APIではHunyuan3DDiTFlowMatchingPipeline.from_pretrained('tencent/Hunyuan3D-2.1')で形状を生成し、Hunyuan3DPaintPipelineでテクスチャを合成する。GradioアプリはREADME記載のモデルパス引数を付けて起動できる。

## 変更履歴

- 2026-12-11: 初回登録

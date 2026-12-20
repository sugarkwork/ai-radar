---
name: "ComfyUI-OrbitX2V"
genre: "video-gen"
url: "https://github.com/OrientLuna/ComfyUI-OrbitX2V"
flags: ["unverified"]
risk_notes: "投稿にあるMiniMax-H3の約3.6倍高速化、VRAM半減、RTX 30/40系向けキャッシュ、RTX 50系で最大1.72倍という各主張は、添付READMEでは同じ条件・対象版の根拠を確認できない。READMEはv0.9.0を示しており、投稿のv0.6.1/v0.7.0とは版が異なる。 GitHub APIでライセンスを確認できていません。"
repo: "OrientLuna/ComfyUI-OrbitX2V"
stars: 24
forks: 1
open_issues: 0
size_kb: 6858
language: "Python"
created: "2026-12-01"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/sep_is_heim/status/2134179926190256193"]
fetched_at: "2026-12-20T08:21:16.314492+00:00"
---

# ComfyUI-OrbitX2V

## 出来ること

- READMEは、ComfyUIで動画または音声付き動画を生成するノード群として説明している。適応型VAEデコードやAV StepCacheなども案内されている。

## 目的・背景

- READMEは、VRAMが限られる環境でのワークフロー実行や、サンプリング・疎アテンション・VAEデコードを個別に選択・調整する用途を説明している。疎アテンションは構図や軌道を変える場合があると記載されている。

## 依存関係

- READMEの手順では、ComfyUI環境に`orbit-x2v`と`requirements.txt`の依存パッケージをインストールする。

## 実行条件

- READMEは推論にCUDAが必要と記載している。Windows Portableでは、`python_embeded`を含むルートフォルダから同梱Pythonを使ってインストールする手順もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI-Managerから`comfyui-orbitx2v`を導入するか、ComfyUIの`custom_nodes`で公式リポジトリをcloneし、ComfyUIと同じPython環境で`python -m pip install -U orbit-x2v`および`python -m pip install -r requirements.txt`を実行してComfyUIを再起動する。重みを`ComfyUI/models/`以下の`diffusion_models/`、`text_encoders/`、`vae/`、`loras/`に配置し、UI用JSONワークフローをComfyUIへ読み込んでチェックポイントを選び実行する。

## 変更履歴

- 2026-12-20: 初回登録

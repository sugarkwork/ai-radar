---
name: "SpheRoPE"
genre: "video-gen"
url: "https://github.com/orhir/SpheRoPE"
repo: "orhir/SpheRoPE"
license: "unknown"
stars: 67
language: "Python"
created: "2026-05-07"
updated: "2026-07-01"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 65309
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された生成品質やVRAM・速度は作者の説明・報告であり、独立した実機検証は未確認。リポジトリはCC BY-NC 4.0。利用するFLUX/LTXモデル重みには各モデル固有のライセンスが適用される。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2137309876565282923"]
fetched_at: "2026-12-28T06:46:37.052011+00:00"
---

# SpheRoPE

## 出来ること

- 事前学習済みのFLUX.1-dev、FLUX.2-devを使う360°正距円筒図法（ERP）画像生成と、LTX-2.3を使うERP動画生成のためのPyTorch実装。READMEは継ぎ目のないパノラマ生成を目的として記載し、SFC spherical RoPEとsemantic-distortion CFGをサンプリングループに加える方法を説明している。

## 目的・背景

- 通常の拡散モデルに軽量な変更を加え、追加学習や画像ごとの最適化なしで、水平の360°接続と極付近の幾何を考慮したERPを生成することを狙うとREADMEに記載。生成品質の説明は作者によるもので、独立実測は未確認。

## 依存関係

- READMEの手順では、CUDAドライバーに合うPyTorchとtorchvision、リポジトリのrequirements.txtを導入する。LTX-2.3を使う場合はLightricksのLTX-2リポジトリ、uv環境、チェックポイント類も必要。FLUXパイプラインではltx_core/ltx_pipelinesは不要と記載されている。

## 実行条件

- README記載のピークVRAM目安は、FLUX.1-devがmodel offloadで約16 GB、sequential offloadで約8 GB、FLUX.2-devが約40 GB／約16 GB、LTX-2.3が単一GPUで約70 GBまたはmulti-GPU時にGPUあたり約25 GB。記載上のテスト環境はFLUX.1がA100 40G、FLUX.2とLTX-2.3がA100 80Gまたは複数GPU。これらはREADMEの作者報告で、他環境での実測を示すものではない。リポジトリはCC BY-NC 4.0で、モデル重みには別ライセンスが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDAドライバーに合うPyTorchを先に導入し、README記載の順に `git clone https://github.com/orhir/SpheRoPE.git`、`cd SpheRoPE`、`pip install -r requirements.txt`、`pip install -e .` を実行する。FLUX.1画像生成例は `python generate_panorama.py --model flux1 --prompt "..." --output pano_flux1.png`。FLUX.2とLTX-2.3はそれぞれ `--model flux2`、`--model ltx23` を指定し、LTX-2.3ではチェックポイントディレクトリも指定する。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "ComfyUI-PTD-Compact"
genre: "video-gen"
url: "https://github.com/Nynxz/ComfyUI-PTD-Compact"
repo: "Nynxz/ComfyUI-PTD-Compact"
license: "Apache-2.0"
stars: 9
language: "Python"
created: "2026-10-22"
updated: "2026-10-28"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 109
archived: false
flags: ["unverified"]
risk_notes: "INT8化による誤差・ファイルサイズ、速度向上、bit一致、プルーニング精度などの数値や性能・品質に関する記述はREADMEにある作者側の報告で、ここでは独立実測していません。SelfLiftについてREADME自身が低解像度で学習されていないモデルを使う速度実験とし、同一seedで通常PTDと比較するよう記載しています。アダプター重みとMiniMax-H3には本リポジトリとは別のライセンスがあるとREADMEにありますが、各モデルリポジトリの条件は未確認です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/superfang119/status/2124355084280852773"]
fetched_at: "2026-12-26T20:39:58.290307+00:00"
---

# ComfyUI-PTD-Compact

## 出来ること

- ComfyUI用のMiniMax-H3 PTDアダプター向けLoader、Sampler、Sigmasノードを提供します。READMEに記載された対応アダプターはEPFL FL2VAの4/6ステップ、Taobao Content AI Ref2VAの4/8ステップとRefAsymOPD Ref2VAの8ステップで、BF16または配布されているINT8形式です。フルまたはprunedベースに対応するとREADMEは説明しています。実験的なSelfLiftサンプラーでは低解像度から高解像度へ段階的に処理する構成も記載されています。

## 目的・背景

- MiniMax-H3 PTDの少ステップアダプターをComfyUIで扱うための軽量ノード群です。READMEによると、公式ComfyUI-PTDパックの実行時コードを同梱し、同パック用ワークフローのノードも登録します。

## 依存関係

- READMEでは、通常のノード導入にpip installは不要としています。SelfLift機能を使う場合は、隣接してcomfyui-SelfLiftをインストールする必要があります。テストではComfyUI環境が必要と記載されています。

## 実行条件

- ComfyUIのcustom_nodes配下へリポジトリをcloneして使います。アダプターファイルはComfyUI/models/ptd/へ配置します。Ref2VAではref2vaベースとMiniMax H3 Reference to Video conditioningを使うようREADMEに記載されています。READMEはBF16、pruned BF16、INT8 ConvRot、pruned INT8 ConvRot、pruned FP8 Scaledを対応形式として挙げ、pruned W6A8は非対応としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodesへ移動して `git clone https://github.com/Nynxz/ComfyUI-PTD-Compact` を実行します。
2. 対応するPTDアダプターファイルを `ComfyUI/models/ptd/` に置きます。
3. `Load Diffusion Model → Load PTD MiniMax-H3 Adapters (compact) → Basic Guider + PTD Sampler (compact) + PTD Sigmas (compact) → SamplerCustomAdvanced` の順に接続します。Ref2VAではref2vaベースを読み込み、MiniMax H3 Reference to Videoでconditioningします。

## 変更履歴

- 2026-12-26: 初回登録

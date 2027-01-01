---
name: "ComfyUI-Sol-Attn2"
genre: "video-gen"
url: "https://github.com/GavChap/ComfyUI-Sol-Attn2"
repo: "GavChap/ComfyUI-Sol-Attn2"
license: "Apache-2.0"
stars: 4
language: "Python"
created: "2026-12-31"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 9
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「2K動画の高精細化も3.32倍高速化」という数値は、添付READMEでは確認できません。READMEはRTX 5070 Tiでの疎化設定による動画品質低下を作者のテストとして報告していますが、独立実測ではありません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mapte_fireball/status/2138807531300688136"]
fetched_at: "2027-01-01T07:40:42.583288+00:00"
---

# ComfyUI-Sol-Attn2

## 出来ること

- ComfyUIのMODELを入力・出力するノードとして、固定betaの疎Attentionとdense 4-bit Attentionを追加します。MiniMax H3のpacked video・audio・text sequenceにも対応するとREADMEにあります。

## 目的・背景

- NVIDIAの4-bit attention kernelであるSol-Attn2をComfyUIに接続し、対応するAttention呼び出しで利用する統合です。READMEは、疎モードでは一部のkey blockを近似し、denseモードでは全blockを選択すると説明しています。

## 依存関係

- README記載の要件は、ComfyUI V3 node APIと`optimized_attention_override`、Git、Python 3.10以上、PyTorch 2.10以上、Ninja、C++ compiler、CUDA Toolkit 12.8以上（`nvcc`を含む）です。requirements.txtはNVIDIAの`sol-attn` packageを固定していると記載されています。

## 実行条件

- Linux上のNVIDIA Blackwell GPUが必要です。READMEに挙げられたGPUはSM120（RTX 5070 Ti、RTX 5090、RTX PRO 6000）またはSM103（B300、GB300）です。ComfyUI 0.49.0で統合をテストしたと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを`ComfyUI/custom_nodes/ComfyUI-Sol-Attn2`へ置き、ComfyUIを実行するものと同じPython環境で`python -m pip install -r custom_nodes/ComfyUI-Sol-Attn2/requirements.txt`を実行して再起動します。ノード一覧のmodel → patchからSol-Attn2を選び、model loader → Sol-Attn2 → samplerの順に接続します。READMEによると、初回の適用可能な呼び出しでkernelがビルドされ、実行確認はComfyUIの端末に出る`Sol-Attn2 active`ログで行えます。

## 変更履歴

- 2027-01-01: 初回登録

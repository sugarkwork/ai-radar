---
name: "ComfyUI-sol-attn"
genre: "video-gen"
url: "https://github.com/Saganaki22/ComfyUI-sol-attn"
repo: "Saganaki22/ComfyUI-sol-attn"
license: "Apache-2.0"
stars: 181
language: "Python"
created: "2026-08-03"
updated: "2026-08-13"
forks: 16
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 384
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/qinghaiwu9527/status/2139018807914246624"]
fetched_at: "2027-01-02T01:24:46.316534+00:00"
---

# ComfyUI-sol-attn

## 出来ること

- ComfyUIで動画拡散モデルの注意機構を疎化するSol-Attnパッチを適用するカスタムノード。汎用モデル向けノードとMiniMax H3専用ノードを提供し、H3向けにはスケジュール付き疎性、conditioning行のexact-KV sink、feed-forwardのchunking、変調処理のfusionなども用意されている。READMEによると、モデルに接続したノードの対象モデルにだけ適用され、未対応の形状やGPUでは通常のattention backendへfallbackする。作者はRTX 5090での性能・精度測定値をREADMEに掲載しているが、これらは作者の報告であり独立実測ではない。

## 目的・背景

- 長い系列を扱う動画拡散モデルのattention計算とメモリ使用量を抑えるため、NVIDIAのSol-Attn Triton reference kernelを基礎にしたComfyUI向け実装。READMEでは、MiniMax H3の融合済みQKVをstrided viewで扱い、Q/K/Vのコピーを避ける構成を説明している。

## 依存関係

- README記載の追加依存はtorchとTriton。スケジュールのグラフ表示にはmatplotlibを使用し、利用可能な場合に限る。

## 実行条件

- README記載の対象GPUはNVIDIA SM86、SM89、SM90、SM100、SM120、SM121。SM86/89/120はpointer forward kernel、SM90/100/121はTMA forward kernelを使う。READMEではSM120をテスト・ベンチマーク済み、SM86をコミュニティ環境でsmoke test済みとしている。対象はComfyUIのカスタムノードで、READMEのversion表記はv0.6.2。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従ってComfyUIへカスタムノードを導入し、対象モデルをSol-Attnノードへ接続して利用する。MiniMax H3では専用Sol Attentionノードを選ぶ。KJNodesのH3パッチと併用する場合、READMEはglobal KJ Sage、KJ MiniMax memory-efficient Sage、当リポジトリのMiniMax Solの順に適用するよう案内している。新しい環境の検証時はstrict modeを使える。

## 変更履歴

- 2027-01-02: 初回登録

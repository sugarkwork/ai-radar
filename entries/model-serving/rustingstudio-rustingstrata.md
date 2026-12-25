---
name: "RustingStrata"
genre: "model-serving"
url: "https://github.com/RustingStudio/RustingStrata"
repo: "RustingStudio/RustingStrata"
license: "unknown"
stars: 1273
language: "Rust"
created: "2026-10-10"
updated: "2026-12-25"
forks: 189
open_issues: 135
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 53903
archived: false
flags: ["unverified"]
risk_notes: "README掲載の速度比較はリポジトリ作者による報告で、独立した実測ではありません。ライセンスはGitHub API上でunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136418186194997710"]
fetched_at: "2026-12-25T20:33:02.408230+00:00"
---

# RustingStrata

## 出来ること

- READMEによると、GGUFモデル向けの推論エンジンで、MoEモデルのうちVRAMに収まらないエキスパートをCPUで実行しながらGPU処理を行います。CUDAとVulkanに対応し、チャットページとOpenAI互換サーバーを備えます。対応モデル名はREADME記載の一覧を参照してください。

## 目的・背景

- READMEは、VRAMに収まらないMoEモデルをCPUとGPUで同時に処理する用途を説明しています。README記載のベンチマーク値は作者による報告で、独立検証済みの結果ではありません。

## 依存関係

- README記載では、CUDAには対応するNVIDIAドライバーとCUDA NVRTCライブラリ、Vulkanには要件を満たすVulkan 1.3ドライバーが必要です。HIPはROCm runtimeとhiprtcを必要とする実験的バックエンドです。ソースビルドはRust 2024 editionを使い、WindowsではVisual Studio C++ Build Toolsの事前導入が案内されています。

## 実行条件

- READMEはWindowsとLinux x86_64向けの導入方法、およびCUDA・Vulkan・HIPのGPU要件を記載しています。GPUなしではCPU referenceを利用できますが遅く、確認用と説明されています。モデルファイルはGGUFを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、導入後に引数なしで起動するとサーバーとチャットページを開始します。既存のGGUFを使う場合は `rustingstrata chat --model path/to/model.gguf --gpu`、サーバー起動は `rustingstrata serve --model path/to/model.gguf --gpu --addr 127.0.0.1:8080` の例があります。

## 変更履歴

- 2026-12-25: 初回登録

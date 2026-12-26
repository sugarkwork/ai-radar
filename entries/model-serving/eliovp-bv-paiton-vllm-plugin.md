---
name: "paiton-vllm-plugin"
genre: "model-serving"
url: "https://github.com/Eliovp-BV/paiton-vllm-plugin"
repo: "Eliovp-BV/paiton-vllm-plugin"
license: "Apache-2.0"
stars: 184
language: "Python"
created: "2026-09-04"
updated: "2026-12-25"
forks: 19
open_issues: 19
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 78630
archived: false
flags: ["unverified"]
risk_notes: "README 冒頭では画像・動画・3Dも扱うと説明していますが、このリポジトリの Quick start にある Muse-Glimmer の基本起動例はテキスト向けです。画像入力には `--vision` が必要と記載されています。ベンチマーク値はREADME内の案内するモデル別資料に基づく作者側の報告で、独立実測ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136655650923163909"]
fetched_at: "2026-12-26T15:29:20.568317+00:00"
---

# paiton-vllm-plugin

## 出来ること

- AMD Radeon GPU 上でチャット・コーディングモデルを vLLM プラグイン経由の OpenAI互換APIとして提供する。README は Paiton 単体で画像・動画・3DもAPI、CLI、ComfyUI経由で扱えると説明している。Muse-Glimmer-1.5-30B は `--vision` を付ける起動例がある。

## 目的・背景

- 作者は、AMD Radeon AI PRO R9700 向けにHIPカーネルを調整してきたエンジンと、その vLLM プラグインを提供すると説明している。READMEに掲載された速度比較とベンチマークは作者側の測定案内であり、独立検証済みの結果としては扱わない。

## 依存関係

- README記載の基本要件は Linux、Docker、Git、curl、対応するAMD GPUドライバー。ComfyUIランチャーではDocker Composeも必要。

## 実行条件

- READMEの基本要件は Radeon AI PRO R9700（32 GB）、Linux x86-64、動作するAMD GPUドライバー、Docker、Git、curl。作者は Ubuntu 24.04、kernel 6.17、amdgpu 7.1.3 でテストしたと記載し、他のバージョンは未テストとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、リポジトリをcloneしてディレクトリに移動後、`bash models/Muse-Glimmer-1.5-30B/run-muse-glimmer.sh` を実行すると3-bit構成を起動する。4-bitは `--weights 4bit` を追加し、画像入力を扱う起動例は `--vision` を追加する。初回起動ではコンテナと重みをダウンロードすると記載されている。

## 変更履歴

- 2026-12-26: 初回登録

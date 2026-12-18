---
name: "radiance-wsl"
genre: "model-serving"
url: "https://github.com/bruns20/radiance-wsl"
repo: "bruns20/radiance-wsl"
license: "Apache-2.0"
stars: 5
language: "Shell"
created: "2026-11-12"
updated: "2026-11-12"
forks: 2
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 27
archived: false
flags: ["unverified"]
risk_notes: "READMEの作者報告では、試行した環境は記載された1構成のみです。他のRDNA4カードは同様に動作する見込みとされていますが未確認で、他のアーキテクチャも未テストです。実用性・再現性は利用環境で確認してください。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121876614740881487"]
fetched_at: "2026-12-18T04:12:42.800412+00:00"
---

# radiance-wsl

## 出来ること

- READMEによると、RadianceをWindows上のWSL2でAMD GPU向けにビルドして実行し、OpenAI互換のAPIサーバーとして提供できます。ROCmランタイムの準備、GPU選択の確認、起動時のウォームアップ、設定用環境変数、既知の問題への対処手順も掲載されています。

## 目的・背景

- READMEは、上流RadianceがLinux専用でWSLをサポートしないため、このリポジトリが4つのパッチ、WSLで動作するROCmランタイム、上流ソースとDockerfileを使うビルドスクリプトを提供する非公式の補助リポジトリだと説明しています。README記載のテスト構成はRadeon AI PRO R9700、Windows 11、WSL2、Ubuntu 26.04、Radiance 1.17.0です。

## 依存関係

- READMEのQuick startではWSLのUbuntuで `git`、`podman`、`curl`、`python3` をインストールします。別途、README記載の手順ではAMDの `rocm_sdk_core` wheelからHIP、HSA、comgr、WSL bridge（librocdxg）を取得します。

## 実行条件

- README記載の確認済み環境は、AMD Radeon AI PRO R9700（gfx1201、32 GB）、Windows 11 build 26200、AMD Adrenalin 26.10.1、WSL 2.7.8、kernel 6.18.33.1、Ubuntu 26.04、podman 5.7、Radiance 1.17.0です。作者はこの構成のみを試し、他のアーキテクチャは未テストとしています。ビルドではWSLのドライブに25〜40 GBほどの空き容量を使い、スクリプトは45 GB未満だと開始を拒否すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、WSL Ubuntuで `sudo apt install git podman curl python3` を実行し、`git clone https://github.com/bruns20/radiance-wsl ~/radiance-wsl && cd ~/radiance-wsl` で取得します。続けて `./make-runtime.sh`、`./build.sh` を実行してランタイムとRadianceを準備し、README記載のHugging Face URLから例示モデルを `~/models/rad/qwen3.8-27b-mxfp4.rad` に保存します。`./run.sh --probe` でGPU選択を確認し、READMEの成功表示例 `probe: OK ... [0:gfx1201]` を確認してから `./run.sh -d` でサーバーを起動します。READMEには停止コマンド `podman stop radiance-wsl` と、WSLディスクを縮小するためのWindows側の手順も記載されています。

## 変更履歴

- 2026-12-18: 初回登録

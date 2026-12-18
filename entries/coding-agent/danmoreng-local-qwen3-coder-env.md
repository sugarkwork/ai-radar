---
name: "Local Qwen Environment"
genre: "coding-agent"
url: "https://github.com/Danmoreng/local-qwen3-coder-env"
repo: "Danmoreng/local-qwen3-coder-env"
license: "MIT"
stars: 115
language: "PowerShell"
created: "2025-08-01"
updated: "2026-12-05"
forks: 14
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 114
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121876614740881487"]
fetched_at: "2026-12-18T04:13:55.088300+00:00"
---

# Local Qwen Environment

## 出来ること

- READMEでは、WindowsとLinux向けのQwen用llama.cpp起動設定を提供し、GGUFモデルの選択、ローカルサーバー起動、対応するOpenAI互換API対応コーディングエージェントへの接続を案内している。Qwen3.8/Qwen3.5のビジョンモデル利用手順も記載されている。

## 目的・背景

- ローカルでのQwenコーディング用途向けに、llama.cppのビルド・起動スクリプトとモデル別設定をまとめたリポジトリ。READMEはQwen3.8-27Bを16GB級GPU向けの推奨プロファイルとして説明している。

## 依存関係

- README記載の導入依存関係は、LinuxではGit、CMake、Ninja、NVIDIA GPU利用時のCUDA Toolkit 12.4以降、またはVulkan関連パッケージ。WindowsではGit、CMake、Ninja、Visual Studio 2022 Build Tools（C++ WorkloadとWindows SDK）、GPU互換性に応じたCUDA Toolkit。Hugging Face CLIは任意で、インストール済みならモデル取得に利用する。

## 実行条件

- READMEによるとLinuxはCUDAまたはVulkan、WindowsはCUDAに対応。Windowsの一般・Qwen3.8向け手順はPowerShell 7を使用し、ソースビルドは管理者権限のPowerShell 7から実行する。READMEはQwen3.8-27Bの16GB NVIDIA GPU向け設定と、Qwen4-35B-A3B Windows設定について作者によるテスト済みと記載している。独立した実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux: `chmod +x install_llama_cpp.sh`、`./install_llama_cpp.sh`でビルド・依存関係の導入を行い、`./select_model.sh`でモデルを選び、NVIDIA GPUなら`./run_llama_cpp_server.sh`、Vulkanなら`./run_llama_cpp_server_vulkan.sh`を実行する。Windowsの一般・Qwen3.8向け手順はPowerShell 7で`./install_llama_cpp.ps1`を実行後、`./run_llama_cpp_server.ps1`または`./run_qwen3_8_optimized.ps1`を起動する。これらはREADMEに記載された手順であり、この審査では実行していない。

## 変更履歴

- 2026-12-18: 初回登録

---
name: "Freefield"
genre: "image-gen"
url: "https://github.com/neuregex/freefield"
flags: ["unverified"]
risk_notes: "モデルごとのライセンスと必要VRAMは個別確認が必要。READMEのGPU実測値は作者側の報告。"
repo: "neuregex/freefield"
stars: 2286
forks: 457
open_issues: 15
size_kb: 147814
language: "Python"
created: "2026-10-20"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/vintcessun/status/2121614450570805255"]
fetched_at: "2026-12-21T08:44:15.669858+00:00"
---

# Freefield

## 出来ること

- ComfyUIのAPI形式ワークフローとapp.jsonから、アプリの画面、実行処理、モデル取得、VRAMマップ、テストを構成する。画像・動画・VFX・音声の制作を扱う。

## 目的・背景

- Higgsfield風の制作スタジオをComfyUIとComfy SDK上に構築し、アプリごとの専用コードを減らす。各アプリはapps/配下のフォルダとして管理する。

## 依存関係

- ComfyUI、Comfy SDK、Node。ローカル実行ではDockerとNVIDIA GPUを使用する。LinuxではNVIDIA Container Toolkitも必要。モデルによってHugging Faceのトークンやライセンスへの同意が必要。

## 実行条件

- WindowsはRTX 20シリーズ以降のNVIDIA GPUを想定し、多くのアプリには24GBを推奨。CUDA 13対応ドライバーとDocker Desktopを確認する。LinuxではDocker EngineとNVIDIA Container Toolkitを用意する。既定パックは64アプリ、22.9GBとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsのPowerShellで `irm https://raw.githubusercontent.com/neuregex/freefield/main/start.ps1 | iex` を実行する。Linuxでは `curl -fsSL https://raw.githubusercontent.com/neuregex/freefield/main/start.sh | bash` を使用する。ブラウザーでスタジオを開き、必要に応じModelsパネルでトークンを入力する。停止は起動した端末でEnter。起動コマンドはリモートスクリプトを直接実行するため、事前に内容を確認すること。

## 変更履歴

- 2026-12-22: 初回登録

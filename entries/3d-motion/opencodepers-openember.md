---
name: "OpenEmber"
genre: "3d-motion"
url: "https://github.com/opencodepers/openember"
repo: "opencodepers/openember"
license: "MIT"
stars: 53
language: "Rust"
created: "2026-12-12"
updated: "2026-12-17"
forks: 3
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 111053
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/dextune/status/2134429489509871671"]
fetched_at: "2026-12-20T15:20:27.707667+00:00"
---

# OpenEmber

## 出来ること

- 公式READMEは、OpenEmberをデスクトップ向けのリアルタイム煙・炎シミュレーターと説明しています。エミッター、力、マスク、コライダー、シミュレーション、レンダーなどのノードをグラフで接続し、入力中にビューポートを更新するとしています。PNG連番、フリップブック、GIF、MP4、EXR画像、VDBボリュームへの書き出しに対応し、Blender、Houdini、Unreal向けに利用できるとREADMEに記載されています。

## 目的・背景

- READMEによると、OpenEmberはオープンな環境で日常的に使われる機能を提供することを目指す、小規模なツールです。READMEは開発状況をearlyとし、バージョン0.23.0で変更が続くと説明しています。

## 依存関係

- READMEはRustとwgpuで構築されていると記載しています。ソースから実行する場合はRust stable 1.95以降が必要です。Linuxでは事前にlibvulkan-dev、mesa-vulkan-drivers、libxkbcommon-dev、libwayland-dev、libx11-dev、pkg-configをインストールする手順が示されています。

## 実行条件

- READMEによるとWindows、macOS、Linuxで動作し、GPUが必要です。必要なGPU APIはLinuxとWindowsでVulkan、macOSでMetal、WindowsではDX12も利用可能とされています。配布ビルドはLinux x86_64、Windows x86_64、macOS arm64向けが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソース実行手順は、Rust stable 1.95以降を用意し、`git clone https://github.com/opencodepers/openember`、`cd openember`、`cargo run --release -p openember-app`を実行することです。Linuxではその前に、README記載のGPU・ウィンドウ関連パッケージをインストールします。

## 変更履歴

- 2026-12-20: 初回登録

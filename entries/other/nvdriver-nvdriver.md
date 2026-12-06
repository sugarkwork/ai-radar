---
name: "nvdriver"
genre: "other"
url: "https://github.com/nvdriver/nvdriver"
repo: "nvdriver/nvdriver"
license: "MIT"
stars: 7209
language: "Rust"
created: "2026-11-27"
updated: "2026-12-06"
forks: 924
open_issues: 129
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 73364
archived: false
flags: ["unverified"]
risk_notes: "READMEの対応範囲や性能・互換性の記述は独立検証していない。個々のGPU、Linuxカーネル、ユーザー空間ドライバ構成での実用性・再現性は未確認。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/cha0tik/status/2129016784141607199"]
fetched_at: "2026-12-06T13:40:04.933999+00:00"
---

# nvdriver

## 出来ること

- Linux向けのRust製NVIDIAカーネルドライバとして、READMEはCUDA計算やPyTorch等の既存ユーザー空間ソフトとの互換、Vulkan/OpenGL、Wayland/X11/KMSによる画面出力、GPUテレメトリなどを説明している。Tesla V100のHBM2クロック調整など、GPU別の機能も記載されている。これらはREADMEに記されたプロジェクト側の説明であり、独立した実機検証結果とは区別する。

## 目的・背景

- NVIDIAのプロプライエタリなカーネルドライバの代替を目指すLinux用ドライバ。READMEは、MaxwellからRubinまでのGPU世代、x86_64とARM64を対象に掲げている。

## 依存関係

- READMEに記載された構成は、LinuxカーネルのC shimとRustのno_stdコア。既存のNVIDIAユーザー空間ライブラリとの互換や、構成に応じたカーネルモジュールのブリッジについて説明がある。個別環境で必要な依存関係の全容はREADME抜粋から確認できない。

## 実行条件

- Linux用。READMEはx86_64およびARM64を挙げ、対応カーネル範囲としてLinux 5.15–7.3+を記載している。GPU世代、カーネル設定、ユーザー空間ドライバ構成によって条件が異なる。Windows版は別リポジトリと明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADMEの範囲では、インストールやビルドの具体的手順を確認できない。

## 変更履歴

- 2026-12-06: 初回登録

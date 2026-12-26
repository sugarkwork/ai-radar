---
name: "open-iov-rs"
genre: "other"
url: "https://github.com/luke/open-iov-rs"
repo: "luke/open-iov-rs"
license: "unknown"
stars: 235
language: "Rust"
created: "2026-12-06"
updated: "2026-12-12"
forks: 21
open_issues: 24
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4850
archived: false
flags: ["unverified"]
risk_notes: "READMEではv0.7.0-alpha.3の実験段階と説明され、実機確認済みは4 GPUに限られる。RTX 40シリーズは保守者による実機未テスト、列挙された他のGPUもコミュニティテスト待ちと記載されている。リポジトリAPI上のライセンスはunknown。READMEにある検証・性能値はプロジェクト側の報告で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2136935589325025505"]
fetched_at: "2026-12-26T23:38:03.100931+00:00"
---

# open-iov-rs

## 出来ること

- READMEでは、Linuxのvfio-mdev上でNVIDIA GPUを複数のVMに分割し、未変更のLinux・Windows NVIDIAゲストドライバーを動かす実験的なRust vGPU実装と説明している。離散GPUでは2 MiB境界にそろえたVRAMスライス（pci-1g、pci-2g、pci-4g、pci-8g）を扱い、RTX 3090とRTX 5090を含むGPUでの検証状況を掲載。これらの検証結果はREADME内のプロジェクト側の報告。

## 目的・背景

- Open-IOVプロジェクトの一部として開発され、READMEは元のアイデアとproof-of-conceptを基にしたRust実装と説明している。隔離コアはVerusで検証したとする一方、hw層とLinux VFIO-mdevカーネルモジュールは未検証と明記している。

## 依存関係

- README記載のホスト条件はLinuxとvfio-mdev。試用案内ではLinux kernel >= 6.13を挙げている。コード依存関係の全一覧は、提示されたREADME本文からは確認できない。

## 実行条件

- READMEの試用案内はNVIDIA RTX 20xx / GTX 16xx、RTX 30xx、RTX 40xx、RTX 50xx GPUとLinuxホストを対象としている。配布済みDKMSバンドルを使う手順ではnightly Rust toolchainは不要と記載。実機確認済みはRTX 2080 SUPER Max-Q、RTX 3090、RTX 5090、DGX Spark GB10。RTX 40シリーズは保守者による実機未テストで、ほかの列挙GPUもコミュニティテスト待ちとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内：1) v0.7.0-alpha.3のReleaseからprebuilt DKMS bundleを入手し、docs/SUPPORTED_GPUS.mdでGPUを確認。2) ./scripts/vgpu-rs-ctl.sh を使ってロード、スライス作成、ゲスト起動、アンロードを行う。ゲストドライバー例としてLinux 570.144またはWindows 572.83を記載。3) 成否やエラーをGitHub Issueへ報告し、lspci、uname、dmesg、ゲストOS・ドライバー情報とnvidia-smi/CUDA/Vulkan/OpenGLの結果を添える。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Apex Neural Rendering (ANR)"
genre: "other"
url: "https://github.com/apex-compute/ANR"
repo: "apex-compute/ANR"
license: "unknown"
stars: 3351
language: "C++"
created: "2026-11-11"
updated: "2026-11-19"
forks: 82
open_issues: 54
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 814
archived: false
flags: ["unverified"]
risk_notes: "ANR FGはREADMEでベータ版とされている。性能や画質の独立検証はしていない。ソースコードは「coming soon」と記載され、ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/Ryrenz/status/2121182540534874418"]
fetched_at: "2026-12-10T17:20:03.542889+00:00"
---

# Apex Neural Rendering (ANR)

## 出来ること

- ANR FGはゲームにフレーム生成を追加するベータ版コンポーネント。READMEによると、NVIDIA GeForce RTX 20～50シリーズ、GTX 16シリーズ、AMD Radeon RX 5000～9000シリーズ、Steam Deck、Intel Arc A/Bシリーズに対応し、Windows 10/11およびProtonを使うLinux・SteamOSで利用できる。nr-recordはゲームがフレーム生成やアップスケーラーに渡す入力をロスレス記録し、録画をフレーム生成DLLで再生して動画・画像として比較するツール。nr-record自体にはフレーム生成機能は含まれない。

## 目的・背景

- 投稿者は、ゲーム側に実装されていない場合や新しいGPUを持たない場合にもフレーム生成を試せるツールとして紹介している。READMEは対応GPU、OS、導入・比較手順を掲載している。性能や画質の効果はこの資料から独立には確認していない。

## 依存関係

- nr-recordの記録・再生には、DLSSフレーム生成対応のD3D12またはVulkanゲームとanr-fg-fullパッケージが必要。Windows 10/11またはProton利用のLinux、PATH上のffmpegとffprobeも必要。DLSS-Gとの再生比較にはNVIDIA RTX 40または50シリーズGPUが必要。

## 実行条件

- ANR FGはベータ版。OptiScaler未導入のゲームにはanr-fg-full、導入済みのゲームにはanr-fg-addonを選ぶ。Windowsではゲームを終了してパッケージを展開し、ゲームの.exeがあるフォルダーを指定してinstall.cmdを実行する。Linux・Steam Deck（Proton）では sh install.sh "<folder>" を実行し、表示されるWINEDLLOVERRIDES="dxgi=n,b" %command%をゲームの起動オプションに設定する（Vulkanゲームではwinmm=n,b）。ゲーム内でフレーム生成を有効にする。アンインストールは同じフォルダーを指定してuninstall.cmdまたはsh uninstall.shを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- nr-recordで比較する手順：1) READMEが指定するFG-V.B18リリースからnr-recordのWindows ZIPまたはLinux tar.gzを取得して展開し、ゲームを終了してゲームの.exeフォルダーを指定しインストーラーを実行する。2) ゲーム内でDLSSフレーム生成を有効にし、F6で記録を開始・停止する。録画はWindowsでは%LOCALAPPDATA%\\nr-record\\、Protonでは~/.local/share/nr-record/に保存される。3) README記載のnr-replayコマンドでANR FGとNVIDIA DLSS-Gをそれぞれ再生し、nr-videoで動画化する。Linuxではnr_replay_wine.pyによる両方の再生コマンドも記載されている。4) viewer/renderer --compare --projectで動画を同期比較する。DLSS-Gの再生にはRTX 40または50シリーズが必要。

## 変更履歴

- 2026-12-10: 初回登録

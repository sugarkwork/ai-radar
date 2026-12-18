---
name: "gem16"
genre: "model-serving"
url: "https://github.com/Danmoreng/gem16"
repo: "Danmoreng/gem16"
license: "unknown"
stars: 7
language: "Cuda"
created: "2026-07-21"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 54
size_kb: 37716
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIのlicense値はunknown。READMEのバッジはApache-2.0を示すが、ライセンスファイル本文は今回確認していないため、適用条件は未確定。README記載の性能値は記録された測定結果であり、独立した再測定ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/ai_hakase_/status/2121876614740881487"]
fetched_at: "2026-12-18T04:13:25.942510+00:00"
---

# gem16

## 出来ること

- READMEによると、Blackwell GPU向けにGemma 4 12B UnifiedとGemma 4 26B A4B Compact Visionをローカル実行する推論スタック。ローカルエージェントサーバーと任意のネイティブデスクトップアプリを備える。12Bはテキスト・画像・音声に対応し、Compact Visionはテキストと画像に対応すると記載されている。

## 目的・背景

- Gemma 4を約16 GBのVRAMを持つ単一GPU上で動かすためのローカル推論環境。READMEは最適化CUDAバックエンドの対象をBlackwell SM120/SM120aとし、サポートするモデルリビジョンを固定している。

## 依存関係

- README記載のソースビルド前提は、Blackwell NVIDIA GPU（最適化推論経路では約16 GB VRAM）、固定版CUDA ToolkitとCUTLASS submodule、CMake 3.28以降、Ninja、C++20コンパイラ。LinuxではOpenGL/X11またはWaylandの開発ライブラリ、WindowsではDirect3D 11を使用する。Windowsの現行環境にはcurlが含まれるとの記載。

## 実行条件

- READMEはLinuxとWindowsのビルド手順を掲載している。サポートされるローカル単一ユーザー構成には最新の公開リリースを使うよう案内し、モデルの固定ダウンロードと起動コマンドはSERVER.mdを参照するよう記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからStudioを起動する手順（README記載）：`git clone --recurse-submodules https://github.com/Danmoreng/gem16.git` の後、`cd gem16`。WindowsはPowerShellで `.\scripts\build.ps1 -Cuda -Test`、続けて `.\scripts\run-studio.ps1`。Linuxは `./scripts/build.sh --cuda --test`、続けて `./scripts/run-studio.sh`。初回起動後、Models画面でプロファイルをインストールして選択する。

## 変更履歴

- 2026-12-18: 初回登録

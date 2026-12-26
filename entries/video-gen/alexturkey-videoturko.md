---
name: "VideoTurko"
genre: "video-gen"
url: "https://github.com/alexturkey/VideoTurko"
repo: "alexturkey/VideoTurko"
license: "MIT"
stars: 363
language: "Python"
created: "2026-11-19"
updated: "2026-12-21"
forks: 67
open_issues: 0
commits_30d: 92
commit_cadence: "daily"
commits_90d: 100
size_kb: 2198
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明では、生成動画を含むモデルの利用・配布・表示に地域制限があり、商用利用にもライセンス条件があります。規約本文はこの確認で取得した資料に含まれないため、利用前にリポジトリ内の docs/LISANS_UYARISI.md を確認してください。クリーンなフォルダでのインストール一連の動作はREADME上で未検証です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2123939945958289503"]
fetched_at: "2026-12-26T05:58:11.996271+00:00"
---

# VideoTurko

## 出来ること

- READMEによると、Windows 10/11でMiniMax H3を使ったテキストからの動画生成に対応し、画像を初期画像にする生成も案内されています。README記載の対象長は通常最大209フレーム（約8.7秒）、初期画像ありでは最大192フレーム（8秒）です。209フレームの生成時間約57分などは作者側の測定として記載され、独立検証ではありません。

## 目的・背景

- 4 GBのGPUを含む限られた環境でMiniMax H3を実行するためのstable-diffusion.cpp向けメモリパッチと実行レシピを提供するリポジトリです。READMEはGTX 1050 Ti 4 GBでの生成例を説明しています。

## 依存関係

- README記載の構成はWindows 10/11 64-bit、NVIDIA GPU（4 GB以上）、RAM 16 GB、空きディスク32 GiB以上です。モデルはリポジトリに含まれず、インストーラーが取得します。

## 実行条件

- READMEは短いパスへの展開、`kur.cmd` または `scripts\kur.ps1` によるインストール、ライセンス確認後の同意、`scripts\uret.ps1` による生成を案内しています。README自身が、クリーンなフォルダでのインストール全体の試験は保留中としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリを短いパス（例 `C:\vt`）に展開し、`kur.cmd` を実行します。モデルライセンスを確認して同意し、インストール完了後に `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\uret.ps1 -Istem docs\ornek_istem_R0.txt -Kare 56` を実行します。READMEはこの例をGTX 1050 Tiで約11分と記載しています。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "All-In-One Music Structure Analyzer"
genre: "other"
url: "https://github.com/mir-aidj/all-in-one"
repo: "mir-aidj/all-in-one"
license: "MIT"
stars: 903
language: "Python"
created: "2023-07-26"
updated: "2024-05-09"
forks: 142
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 278
archived: false
flags: ["unverified"]
risk_notes: "投稿者は映像編集でカットを音楽の拍に合わせる用途を述べているが、READMEが説明するのは音楽構造解析であり、映像編集やカット同期機能は確認できない。投稿者が示した用途・効果は独立に確認されていない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/thegreatest_sv/status/2121991111648399669"]
fetched_at: "2026-12-19T12:24:33.155859+00:00"
---

# All-In-One Music Structure Analyzer

## 出来ること

- READMEによると、音声からテンポ（BPM）、ビート、ダウンビート、機能的な区間境界、区間ラベル（intro、verse、chorus、bridge、outroなど）を推定するモデルを提供する。解析結果はJSON等で取得できる。可視化と、ビート・ダウンビート・区間境界の音を元の音声に重ねる機能も記載されている。

## 目的・背景

- 音楽構造解析のためのパッケージ。投稿者は編集時に曲の拍を使う用途を紹介しているが、READMEに映像編集機能の記載はない。

## 依存関係

- READMEの導入手順では、先にPyTorchを環境に合わせてインストールし、LinuxおよびWindowsではNATTENが必要としている（macOSではallin1とともに自動インストールと記載）。続けてmadmomをGitHubから、allin1をpipから導入する。MP3対応にはFFmpegが任意で必要。

## 実行条件

- READMEはLinux、Windows、macOS向けのNATTEN導入条件を説明し、CLIの計算デバイスはCUDAが利用可能ならCUDA、そうでなければCPUを既定としている。対応OSの網羅的な一覧や必要なPython・PyTorchのバージョンは、添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：1) 環境に合うPyTorchをインストールする。2) Linux/WindowsではNATTENを導入する（WindowsはREADMEにあるソースビルド手順を参照）。3) `pip install git+https://github.com/CPJKU/madmom` と `pip install allin1` を実行する。4) 音声を解析するには `allin1 your_audio_file.wav` を実行する。CLIの既定出力先は `./struct`。これらはREADME記載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-19: 初回登録

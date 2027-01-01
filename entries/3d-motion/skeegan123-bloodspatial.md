---
name: "BloodSpatial"
genre: "3d-motion"
url: "https://github.com/Skeegan123/bloodspatial"
repo: "Skeegan123/bloodspatial"
license: "MIT"
stars: 52
language: "Python"
created: "2026-12-25"
updated: "2027-01-01"
forks: 6
open_issues: 45
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13104
archived: false
flags: ["unverified"]
risk_notes: "READMEは初期開発段階で、再構成の歪みや不正確さが起こり得るとして結果の再確認を求めている。記載の実行時間は作者報告であり、独立実測ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137715236266545195"]
fetched_at: "2027-01-01T06:11:05.354951+00:00"
---

# BloodSpatial

## 出来ること

- 写真または未ステッチの360°動画から3Dシーンを再構成する。カメラ経路の確認、欠損の修復、Gaussian splatのローカル学習に対応するとREADMEに記載されている。

## 目的・背景

- READMEは本プロジェクトを初期開発段階と説明し、歪みや不正確な再構成が起こり得るため、結果を確認するよう注意している。

## 依存関係

- README記載のビルド条件は、Windows x86-64ではPowerShellセットアップ手順、Apple siliconではBlood 0.0.26とXcode Command Line Tools、x86-64 LinuxではClangとLLD。5枚写真の例ではPython 3とcurlを使って約70 MBのデータを取得する。

## 実行条件

- READMEにはWindows x86-64、Apple silicon、x86-64 Linuxの条件が記載されている。Apple M4 Proでの作者報告として、5枚写真をCPUで0.324秒、22分のInsta360 X5動画をMetalで11分30秒で処理した例がある。写真の時間は5回実行の中央値、動画の時間は単一の過去実行で、どちらもsplat学習時間を含まない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `blood pkg fetch` を実行し、`mkdir -p bin runs` の後、`blood build --release --opt 3 --lto full bsfm.main -o bin/bsfm` でビルドする。5枚写真の例は `python3 datasets/fetch.py`、続けて `BLOOD_THREADS=8 bin/bsfm datasets/fountain-p11.json datasets/local/images runs/fountain --backend cpu` を実行する。出力の `runs/fountain/cloud.ply` は点群ビューアで開ける。

## 変更履歴

- 2027-01-01: 初回登録

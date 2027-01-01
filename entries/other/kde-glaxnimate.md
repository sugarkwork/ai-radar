---
name: "Glaxnimate"
genre: "other"
url: "https://github.com/KDE/glaxnimate"
repo: "KDE/glaxnimate"
license: "unknown"
stars: 58
language: "C++"
created: "2023-11-12"
updated: "2026-12-31"
forks: 13
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 22
size_kb: 43020
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 候補のGitHubリポジトリに対し、READMEは最新コードの取得先として別のGitLabリポジトリ https://gitlab.com/mattbas/glaxnimate を案内している。両リポジトリの関係は添付READMEからは確定できない。 READMEは最新コードの取得先としてGitLabの https://gitlab.com/mattbas/glaxnimate を案内しています。対象のGitHubリポジトリとの関係はREADMEの記載だけでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137913276994326754"]
fetched_at: "2027-01-01T11:51:47.027560+00:00"
---

# Glaxnimate

## 出来ること

- READMEでは「A simple vector graphics animation program.」と説明されています。

## 目的・背景

- ベクターグラフィックスのアニメーションを作成するソフトです。

## 依存関係

- ビルド依存関係として、C++17準拠コンパイラ、Qt 6.2以上、CMake 3.5以上、Python 3、Potrace、libav（libavformat、libswscale、libavcodec、libavutil）59以上、libarchive、KF6が記載されています。

## 実行条件

- READMEにはDebian系、Arch系、macOS、Windows、Android向けのビルド手順があります。WindowsはMSYS2のMingw-w64 64 bitを選ぶ手順です。AndroidはAPKのビルド・実行手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからビルドする場合、README記載の基本手順はサブモジュールを更新し、`mkdir build`、`cd build`、`cmake ..`、`make -j 4` の順です。ビルドディレクトリ内の `bin/glaxnimate` に実行ファイルが生成されると説明されています。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "Opus 5.6 + C++ + Muse Video 2"
genre: "video-gen"
url: "https://github.com/chorume-dev/opus56-muse2"
repo: "chorume-dev/opus56-muse2"
license: "unknown"
stars: 19
language: "C++"
created: "2026-12-23"
updated: "2026-12-23"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 92044
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順・機能説明はリポジトリ記載に基づくもので、実行や再現性は独立確認していない。リポジトリのライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/lwssfxhj/status/2138918810824651201"]
fetched_at: "2027-01-01T18:19:57.332544+00:00"
---

# Opus 5.6 + C++ + Muse Video 2

## 出来ること

- C++でグレー形状の動画ガイドを作り、ショットリスト、カメラ移動、時間、カットを事前に確認する。READMEには30秒・9カットの作例と、HiggsfieldのMuse Image 2およびMuse Video 2を使う制作手順、プロンプト例が掲載されている。

## 目的・背景

- READMEでは、動画生成前にカメラやカットを計画し、グレー形状のガイドで構成を整えてからビジュアルを適用する流れを説明している。クレジット消費を抑えられるという説明は投稿者の主張で、独立確認はしていない。

## 依存関係

- README記載の前提はClaude CodeとClaude Opus 5.6、C++コンパイラ（clang++またはg++）、FFmpeg、Claude Codeに接続したHiggsfield MCP。

## 実行条件

- READMEにはmacOS/Linux向けのシェルスクリプトとWindows向けの.cmdコマンドが記載されている。C++レンダラーは外部依存なしと説明されている。各環境での実行確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 素材画像とアプリの流れを用意し、ショットリストを作成する。`higgsfield-motion-guide/make_guide.sh films/portaria_demo.shots`（Windowsでは`make_guide.cmd films\portaria_demo.shots`）でガイドを生成し、`bin/motionguide films/portaria_demo.shots --plan`で時間とカットを確認する。その後、Higgsfield MCPを使った静止画・動画生成手順に進む。

## 変更履歴

- 2027-01-01: 初回登録

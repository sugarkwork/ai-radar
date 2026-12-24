---
name: "AnyHair"
genre: "3d-motion"
url: "https://github.com/baitouwuya/any-hair"
repo: "baitouwuya/any-hair"
license: "unknown"
stars: 314
language: "C++"
created: "2026-11-24"
updated: "2026-12-23"
forks: 39
open_issues: 0
commits_30d: 94
commit_cadence: "daily"
commits_90d: 94
size_kb: 853209
archived: false
flags: ["unverified"]
risk_notes: "投稿には「無料 / Apache 2.0」とありますが、取得済みREADME本文とリポジトリAPI情報ではライセンスを確認できません。ライセンス条件は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/nagi_aiwatch/status/2135912277719318930"]
fetched_at: "2026-12-24T06:48:38.698914+00:00"
---

# AnyHair

## 出来ること

- 髪・ひげのポリゴンメッシュを、BlenderのHair Curves、Beta Hair Cards、Unreal Engine向けGroom、編集可能なMaya XGenなどへ変換するツールです。READMEにはBlenderアドオン、Windows向けCLI/MCP、ブラウザー版の利用方法が記載されています。

## 目的・背景

- スカルプトまたはAI生成の髪・ひげメッシュを、編集可能なグルームや各種エンジン向け形式に変換する用途としてREADMEで説明されています。

## 依存関係

- ソースからビルドする場合、Python 3.11以降（macOSではシステムPython 3.9以降も対応と記載）とC++20コンパイラーが必要です。WebGPU Studioをローカル実行する手順では、webディレクトリでpnpm install、pnpm devを実行します。

## 実行条件

- BlenderアドオンはBlender 5.3以降とREADMEに記載されています。Windows x64向けのCLI配布物も案内されています。ブラウザー版はChromeまたはEdgeでWebGPUを有効にして利用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- BlenderではGitHub Releasesのv1.4.0からアドオンZIPを取得し、Edit > Preferences > Get Extensions > Install from Diskでインストールします。髪またはひげのメッシュを選択し、3D ViewportのNパネルにあるAnyHairからCurvesまたはHair Cards (Beta)を選び、Convertを実行します。

## 変更履歴

- 2026-12-24: 初回登録

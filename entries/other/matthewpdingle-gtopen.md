---
name: "GTOpen"
genre: "other"
url: "https://github.com/MatthewPDingle/GTOpen"
repo: "MatthewPDingle/GTOpen"
license: "Apache-2.0"
stars: 259
language: "Python"
created: "2026-06-13"
updated: "2026-12-31"
forks: 80
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1142566
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/lunkertw/status/2138107006003433978"]
fetched_at: "2026-12-31T12:41:39.433440+00:00"
---

# GTOpen

## 出来ること

- READMEによると、ノーリミット・ホールデムのGTOソルバー。ヘッズアップのフロップ・ターン・リバーを解き、2〜9人のプリフロップ、ノードロック、プレイヤーモデル、集計レポート、ハンド履歴の検査、ICMに対応すると説明されています。3人ポストフロップと4人ターン・リバーはベータ版です。

## 目的・背景

- READMEは、自分のマシンで動かすオープンソースのGTOソルバーと説明しています。戦略の計算・閲覧に加え、プレイヤー傾向を使った分析や自身のハンドの確認を提供するとしています。

## 依存関係

- ソースからビルドする場合、Rust 1.98以降とGitが必要です。WindowsではRust MSVCツールチェーンとVisual Studio Build Toolsの「Desktop development with C++」ワークロードが必要。NVIDIA GPU利用時はPythonとNVIDIAドライバーに加え、CUDA runtime compilerの導入手順が記載されています。

## 実行条件

- READMEによると、Windows 10/11向け配布版、macOS 13以降向け配布版があり、ソースからはLinux/WSLでも起動できます。CPUで実行でき、対応環境ではNVIDIA CUDA、AMD HIP、Apple siliconのGPUも利用すると説明されています。配布版はローカルサーバーを起動してブラウザーで使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsまたはMacはREADME記載の配布版を取得して起動します。ソースからビルドする場合はRust 1.98以降とGitを用意し、`git clone --filter=blob:none https://github.com/MatthewPDingle/GTOpen.git` の後、Windowsでは `GTOpen.cmd`、Linux/WSLとmacOSでは `./start.sh` を実行します。

## 変更履歴

- 2026-12-31: 初回登録

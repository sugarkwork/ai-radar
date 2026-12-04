---
name: "QuantConnect LEAN"
genre: "finance-quant"
url: "https://github.com/QuantConnect/Lean"
repo: "QuantConnect/Lean"
license: "Apache-2.0"
stars: 22770
language: "C#"
created: "2014-11-28"
updated: "2026-11-27"
forks: 5469
open_issues: 344
commits_30d: 91
commit_cadence: "daily"
commits_90d: 100
size_kb: 589822
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/51bodila/status/2126442784148337083"]
fetched_at: "2026-11-29T01:37:13.667668+00:00"
---

# QuantConnect LEAN

## 出来ること

- LEANはイベント駆動型のアルゴリズム取引プラットフォーム。READMEでは、代替データとライブ取引への対応、モジュールごとの交換・カスタマイズ性を説明している。LEAN CLIを使うと、プロジェクト作成、ローカルでのバックテスト・最適化、ライブ取引、Dockerを使ったJupyter Lab環境の起動ができる。

## 目的・背景

- 定量開発者向けに、複数の金融市場を対象としたアルゴリズム取引の開発・実行を支援するオープンソース基盤として紹介されている。

## 依存関係

- README記載のローカル開発手順では.NET 10 SDKを使う。CLIのバックテスト、最適化、ライブ取引、Jupyter Labの各手順ではDockerを使う。

## 実行条件

- READMEはmacOS、Linux（Debian/Ubuntu）、Windowsでのローカル開発手順を案内している。macOSとLinuxでは.NET 10を導入してdotnet buildし、Launcher/bin/DebugからランチャーDLLを実行する。WindowsではVisual Studioでソリューションをビルドし、F5で実行する。CLIのインストールはpip install lean。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は、pip install leanでインストールし、lean project-createでプロジェクトを作成、lean backtestでローカルバックテストを実行する。CLIの各コマンドはDockerを使うと記載されている。

## 変更履歴

- 2026-12-04: 初回登録

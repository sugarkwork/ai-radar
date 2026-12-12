---
name: "KiCad Routing Tools"
genre: "other"
url: "https://github.com/drandyhaas/KiCadRoutingTools"
repo: "drandyhaas/KiCadRoutingTools"
license: "MIT"
stars: 958
language: "Python"
created: "2025-12-13"
updated: "2026-12-12"
forks: 148
open_issues: 104
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 107380
archived: false
flags: ["unverified"]
risk_notes: "X投稿にある「KiCad公式Plugin and Content Manager repositoryでtesting扱い」という掲載状況は、添付READMEでは確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/dextune/status/2121399965897372043"]
fetched_at: "2026-12-12T22:18:58.016418+00:00"
---

# KiCad Routing Tools

## 出来ること

- KiCad 9およびKiCad 10向けのRust高速化A*自動配線ツール。READMEでは、GUIプラグインとCLIの両方を提供し、複数レイヤーの配線、自動ビア挿入、バッチ配線、差動ペア配線、長さ合わせ、配線後の検査機能などを説明しています。これらはREADMEに記された機能であり、ここでは独立した動作確認をしていません。

## 目的・背景

- READMEでは、KiCad PCBの自動配線とスクリプトによる自動化を目的として説明しています。

## 依存関係

- READMEのQuick StartではPython依存パッケージをrequirements.txtからインストールし、Rustルーターをbuild_router.pyで導入する手順です。通常はOS向けの事前ビルドを取得し、Rustツールチェーンは不要と説明されています。

## 実行条件

- README記載の対応対象はKiCad 9およびKiCad 10です。事前ビルドの対象OSはLinux x86_64、macOS arm64、macOS x86_64、Windows x86_64。CLIはPython 3を使う手順で、Windowsではpy -3またはpythonを案内しています。KiCadプラグインはKiCad付属のPythonを使うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、リポジトリをcloneするかZIPを取得して展開し、実行用Pythonで `python3 -m pip install -r requirements.txt` を実行、その後 `python3 build_router.py` でRustルーターを導入します。READMEでは、通常はOS向け事前ビルドが取得されると説明しています。

## 変更履歴

- 2026-12-12: 初回登録

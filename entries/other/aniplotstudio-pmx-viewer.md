---
name: "PMX Viewer"
genre: "other"
url: "https://github.com/AniPlotStudio/PMX-Viewer"
repo: "AniPlotStudio/PMX-Viewer"
license: "unknown"
stars: 140
language: "Swift"
created: "2026-12-08"
updated: "2026-12-11"
forks: 18
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 12360
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindows版UIは英語のみ。ライセンスはPolyForm Noncommercialで、商用利用条件の詳細はLICENSE.mdで確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132098216732848217"]
fetched_at: "2026-12-26T23:49:03.173529+00:00"
---

# PMX Viewer

## 出来ること

- `.pmx`モデルを3Dプレビューし、Textured、Flat、Clay、Textured + Wireframe、Wireframe、Normalsの6表示モードで確認できる。素材ごとの表示・非表示または単独表示、欠落テクスチャの一覧確認、暗色・明色背景、床グリッドに対応するとREADMEに記載。モデル固有のtoon/sphereテクスチャを使ったMMD風シェーディングも説明されている。

## 目的・背景

- MMDモデルを重い制作ソフトを起動せずに閲覧・確認するためのmacOS/Windows向けネイティブビューア。READMEでは、FinderとFile Explorerでのプレビューと実サムネイル生成を案内している。

## 依存関係

- READMEに記載された利用者側の依存関係は特になし。macOS版はSwift、Windows版はRust製と説明されている。

## 実行条件

- macOS 13 Ventura以降（Apple siliconまたはIntel）、Windows 10以降（x64またはARM64）。READMEによると、MacではQuick Look拡張、WindowsではExplorerのサムネイル・プレビュー欄連携を登録できる。Windows UIは英語、Mac UIは英語・簡体字中国語・日本語・韓国語。

対応言語: 不明（確認資料に明記なし）。
日本語対応: macOS版のUIは日本語対応。Windows版UIは英語のみ。（出典: https://github.com/AniPlotStudio/PMX-Viewer）

## 最短手順

- Mac: README記載のTerminal用インストールコマンドを実行し、アプリをApplicationsから一度起動して拡張を登録後、Finderで`.pmx`を選択してSpaceを押す。Windows: README記載のPowerShell用インストールコマンドを実行し、ExplorerのPreview paneを有効にして`.pmx`を選択する。コマンドは公式READMEのInstallation節を参照。

## 変更履歴

- 2026-12-26: 初回登録

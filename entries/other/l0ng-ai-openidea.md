---
name: "OpenIDEA"
genre: "other"
url: "https://github.com/l0ng-ai/openidea"
flags: ["unverified"]
risk_notes: "ベンチマークは作者がfreqtrade（約770ファイル）を対象に、キャッシュを温めた状態で5回測定した中央値。READMEはIntelliJ IDEAのPython解析の方が深く、Ready時点で同じ処理量ではないと説明している。独立した実測値ではない。"
repo: "l0ng-ai/openidea"
stars: 17253
forks: 1732
open_issues: 629
size_kb: 663704
language: "TypeScript"
created: "2026-10-21"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2124333294518964257"]
fetched_at: "2026-12-26T17:49:06.080976+00:00"
---

# OpenIDEA

## 出来ること

- IntelliJ IDEA風のキーマップ、ツールウィンドウ、検索操作を備えるネイティブIDE。エディター、コードインサイト、デバッガー、Git、ターミナル、データベース・HTTPクライアントを提供し、60以上の言語に対応するとREADMEに記載。プラグインはWebAssemblyコンポーネントとして動作し、アクション、補完、クイックフィックス、ツールウィンドウ、カスタムエディター、テーマ、ファイルアイコン、言語を追加できる。プラグインAPIはプレビュー段階。

## 目的・背景

- IntelliJ IDEAの操作習慣をRustコアのネイティブアプリで提供することを目的とする。README掲載のfreqtradeベンチマークでは、OpenIDEAとIntelliJ IDEA 2026.2.3を比較している。結果は作者が示す測定値であり、Python解析の深さが異なるためReady時点の作業内容は同一ではないとREADMEに明記されている。

## 依存関係

- READMEにはビルドや実行に必要な依存関係の一覧は記載されていない。macOSではHomebrew Caskによるインストール方法として `brew install --cask l0ng-ai/tap/openidea` が案内されている。

## 実行条件

- macOS、Windows、Linux向けビルドがある。macOSではHomebrew Caskでインストール可能。READMEには個別のOSバージョンやハードウェア要件は記載されていない。

対応言語: READMEは60以上の言語をサポートすると記載。具体的な言語一覧や各言語の機能範囲はこのREADME記載範囲では不明。（出典: https://github.com/l0ng-ai/openidea）
日本語対応: README自体には日本語版がある。アプリのUIまたはコード機能が日本語に対応するかはREADMEから確認できない。（出典: https://github.com/l0ng-ai/openidea）

## 最短手順

- GitHub Releasesの最新リリースから対象OS向けビルドを取得する。macOSでは `brew install --cask l0ng-ai/tap/openidea` でもインストールできる。プラグインはSettings › Pluginsから導入できる。

## 変更履歴

- 2026-12-26: 初回登録

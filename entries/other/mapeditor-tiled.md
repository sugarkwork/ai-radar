---
name: "Tiled"
genre: "other"
url: "https://github.com/mapeditor/tiled"
repo: "mapeditor/tiled"
license: "unknown"
stars: 13163
language: "C++"
created: "2011-02-27"
updated: "2026-12-15"
forks: 2017
open_issues: 867
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 39
size_kb: 105434
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/unicodef1wn/status/2132701206975795264"]
fetched_at: "2026-12-16T03:45:33.362670+00:00"
---

# Tiled

## 出来ること

- 公式READMEによると、TiledはRPG、プラットフォーマー、Breakoutクローンなど、タイルベースのゲーム向けの汎用マップエディターです。マップのサイズ、タイルサイズ、レイヤー数、タイル数に制限はなく、マップ・レイヤー・タイル・オブジェクトに任意のプロパティを設定できます。独自のTMXマップ形式は複数のタイルセットに対応します。

## 目的・背景

- タイルベースのゲーム向けに、柔軟なマップ作成と編集を提供するソフトウェアです。候補投稿は「20個のリポジトリをエージェントに与えるとGPT 6.3 Astraが一流のゲームスタジオになる」と述べています。これは投稿者の説明であり、READMEはこの効果を確認していません。

## 依存関係

- ソースからビルドする場合、Qt 6.2以上の開発ライブラリとQbsが必要です。Pythonプラグインをビルドする場合はPython 3開発ライブラリも必要です。libtiledquick（既定ではビルドされない）のコンパイルにはVulkanヘッダーが必要です。

## 実行条件

- 公式READMEでは、GitHub Releasesまたはitch.ioからダウンロードでき、主要なOS向けに提供されると説明しています。Linuxではディストリビューションのパッケージ、AppImage、Flatpak、snapも案内されています。ソースからビルドする場合は、OSに応じたQt開発環境とQbsなどが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからビルドする場合、まずOSに応じてQt 6.2以上の開発ライブラリとQbsを用意します。コマンドラインでは `qbs setup-toolchains --detect` でツールチェーンを設定し、`qbs` でビルド、`qbs run -p tiled` で起動します。Qt Creatorを使う場合は `tiled.qbs` を開いて実行できます。

## 変更履歴

- 2026-12-16: 初回登録

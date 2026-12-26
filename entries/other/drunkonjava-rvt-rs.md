---
name: "rvt-rs"
genre: "other"
url: "https://github.com/DrunkOnJava/rvt-rs"
repo: "DrunkOnJava/rvt-rs"
license: "Apache-2.0"
stars: 185
language: "Rust"
created: "2026-04-19"
updated: "2026-12-25"
forks: 57
open_issues: 92
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 62486
archived: false
flags: ["unverified"]
risk_notes: "機能の対応状況はRevitのリリース、ファイル種別、機能ごとに異なり、要素や形状を復元できるとは限りません。READMEは出力に近似または欠落があり得るため診断を確認するよう案内しています。READMEはmainの説明で、最新リリースv0.31.0より先行する場合があります。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136719098000368080"]
fetched_at: "2026-12-26T18:33:46.030734+00:00"
---

# rvt-rs

## 出来ること

- `.rvt`、`.rfa`、`.rte`、`.rft`を読み、メタデータ、プレビュー画像、埋め込みスキーマを取得します。対応するRevitリリースでは、壁、床、屋根、ドア、窓、階段、カーテンウォール、家具、MEP、構造などの要素を復元し、IFC4、glTF、平面SVG、CSVへ出力できます。CLI、Rustライブラリ、Pythonバインディング、ブラウザー内でファイルを読むビューアー、読み取り専用MCPサーバーを提供します。

## 目的・背景

- RevitをインストールせずにRevitプロジェクト、ファミリ、テンプレートファイルを調査・出力するためのオープンソースツールキットです。公開されたファイル形式の観察に基づいて開発され、Autodeskとは提携していません。READMEは、要素や形状の復元可否がリリースやファイル種別に依存すると説明しています。

## 依存関係

- READMEに記載された利用方法は、GitHub ReleasesのLinux・macOS・Windows向けバイナリ、コンテナイメージ、`cargo install rvt --locked`、Python向けの`pip install rvt`、MCPサーバー向けの`cargo install rvt-rs-mcp --locked`、またはブラウザー内ビューアーです。個別の依存関係や各配布形態の追加条件は添付READMEの範囲では確認できません。

## 実行条件

- README記載の最新リリースはv0.31.0（2026-12-23）。コマンド例は`rvt-info model.rvt`、`rvt-ifc model.rvt -o model.ifc --diagnostics model.diagnostics.json`、`rvt-elements model.rvt --counts`です。Pythonでは`import rvt`して`rvt.RevitFile("model.rvt")`を使い、`write_ifc()`でIFC4 STEP文字列を取得できます。`rvt-views`は`cargo install rvt --features unstable-research`で利用する機能として記載されています。READMEはmainの説明で、v0.31.0より先行することがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIでファイル情報と要素数を確認するには、`rvt-info model.rvt`と`rvt-elements model.rvt --counts`を実行します。IFC4出力と診断ファイルを作る例は`rvt-ifc model.rvt -o model.ifc --diagnostics model.diagnostics.json`です。出力には近似または未収録の内容があり得るため、READMEは診断を確認してから測定や調整に利用するよう案内しています。

## 変更履歴

- 2026-12-26: 初回登録

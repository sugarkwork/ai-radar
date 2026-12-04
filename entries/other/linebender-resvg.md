---
name: "resvg"
genre: "other"
url: "https://github.com/linebender/resvg"
repo: "linebender/resvg"
license: "Apache-2.0"
stars: 4231
language: "Rust"
created: "2016-10-27"
updated: "2026-11-27"
forks: 400
open_issues: 161
commits_30d: 41
commit_cadence: "daily"
commits_90d: 68
size_kb: 26392
archived: false
flags: ["unverified"]
risk_notes: "SVG 2対応は作業中。SVG Tiny 1.2、アニメーション、スクリプトなど動的機能は対象外。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:41:31.911684+00:00"
---

# resvg

## 出来ること

- 静的SVGファイルをレンダリングするRustライブラリで、CライブラリおよびCLIとしても利用できます。READMEではSVG 1.1のエッジケースを含む対応を目指し、約1,600件のSVGからPNGへの回帰テストを備えると説明しています。SVG 2対応は作業中です。

## 目的・背景

- 高速・小型・ポータブルなSVGライブラリを目指しています。SVGの解析と描画を分離し、解析側のusvgを使って独自の描画処理を構築できます。READMEによると、CLIは5MB未満で外部依存を必要とせず、システムライブラリに依存しないため対応プラットフォーム間で再現可能な描画結果を目指しています。

## 依存関係

- 描画にtiny-skiaを使用します。SVG解析は別ライブラリのusvgに分かれています。

## 実行条件

- Rust 1.89.0以降。Rustをコンパイルできる環境で利用可能とREADMEに記載されています。WASMにも対応するとされていますが、特定のCPUアーキテクチャやモバイルOSではシステムフォント読み込みに難点がある場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではCLI利用、ライブラリ利用それぞれの具体的な導入・実行コマンドは示されていません。CLIまたはRust/Cライブラリとして利用できます。

## 変更履歴

- 2026-12-04: 初回登録

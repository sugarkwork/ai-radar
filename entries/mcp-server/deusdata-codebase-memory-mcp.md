---
name: "codebase-memory-mcp"
genre: "mcp-server"
url: "https://github.com/DeusData/codebase-memory-mcp"
repo: "DeusData/codebase-memory-mcp"
license: "MIT"
stars: 50407
language: "C"
created: "2026-02-24"
updated: "2026-12-27"
forks: 4196
open_issues: 567
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 414952
archived: false
flags: ["unverified"]
risk_notes: "The supplied README ends during the Quick Start section, so the remaining setup steps and detailed runtime requirements could not be checked. Performance claims are project-reported; no independent reproduction was provided."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2125007443981996406"]
fetched_at: "2026-12-27T18:33:30.450355+00:00"
---

# codebase-memory-mcp

## 出来ること

- READMEによると、コード、文書、設定、インフラを永続的なローカル知識グラフに接続し、MCP経由でコーディングエージェントに構造的な文脈を提供するほか、CLIから直接問い合わせられる。機能として、シンボル・テキスト・意味検索、呼び出し元や依存関係の追跡、文書セクションやPDFテキストページの索引、対応するインフラ設定間の関係追跡を挙げている。READMEは焦点を絞ったグラフ検索でファイル再読込やトークン使用を減らせると説明し、測定結果を案内しているが、ここでは独立再現していない。

## 目的・背景

- READMEは、ソースコードから周辺システムまでを把握し、未知の機能の探索、サービスをまたぐ呼び出しの追跡、デプロイ設定とソースの対応付け、変更の影響範囲の調査を支援することを目的として説明している。処理とグラフ保存はローカルで行うと記載。

## 依存関係

- READMEは、標準リリースのネイティブ実行環境にDockerや言語ランタイムは不要で、パーサー文法を同梱すると説明している。CBM LensのブラウザーAIを有効にするとモデルを任意でダウンロードできる。

## 実行条件

- README冒頭ではmacOS、Linux、Windowsを対応プラットフォームとして示し、macOS/Linux向けインストール例とWindows向けPowerShell見出しを掲載している。README本文がQuick Start途中で終わっているため、個別OSの要件や残りの導入条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにあるmacOS/Linux向けの例は `curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash`。インストール後の起動例は `codebase-memory-mcp daemon start --open --port=9749`。Windowsの手順は提供されたREADME抜粋では見出し以降を確認できない。

## 変更履歴

- 2026-12-27: 初回登録

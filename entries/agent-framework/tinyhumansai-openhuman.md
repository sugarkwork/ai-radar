---
name: "OpenHuman"
genre: "agent-framework"
url: "https://github.com/tinyhumansai/openhuman"
repo: "tinyhumansai/openhuman"
license: "GPL-3.0"
stars: 42946
language: "Rust"
created: "2026-02-18"
updated: "2026-11-24"
forks: 4229
open_issues: 309
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 455640
archived: false
flags: ["unverified"]
risk_notes: "READMEではearly betaと明記されている。性能・費用・大規模実行に関する数値は配布者の説明で、独立検証は未確認。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_suxiaole/status/2126523979456496055"]
fetched_at: "2026-11-29T05:31:36.424694+00:00"
---

# OpenHuman

## 出来ること

- 複数のAIエージェントを実行するハーネスとして、デスクトップアプリまたはRustライブラリを提供する。READMEは、ツール結果の圧縮、ツール検索、機能のオンデマンド読み込み、メモリ機能を説明している。500体以上を10ドルのVPSで実行できるなどの数値は配布者の主張。

## 目的・背景

- READMEによれば、多数のエージェント実行で負荷となるプロセス数やモデルに送るテキスト量、ツール検索、機能読み込みを効率化することを目的としている。

## 依存関係

- README抜粋から具体的な依存関係は確認できない。

## 実行条件

- デスクトップ版はmacOS、Windows、Linux向けの配布形式が案内されている。端末からはmacOS/Linux向けシェルスクリプトまたはWindows PowerShellスクリプトによるインストール手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはデスクトップアプリまたは最新リリースからのインストールを案内している。macOS/Linuxでは `curl -fsSL https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh | bash`、Windows PowerShellでは `irm https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.ps1 | iex` の手順を掲載。macOS/Linux向けスクリプトには `bash -s -- --dry-run` による事前確認方法も記載されている。

## 変更履歴

- 2026-12-04: 初回登録

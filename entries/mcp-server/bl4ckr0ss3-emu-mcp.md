---
name: "emu-mcp"
genre: "mcp-server"
url: "https://github.com/bl4ckr0ss3/emu-mcp"
repo: "bl4ckr0ss3/emu-mcp"
license: "MIT"
stars: 35
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
forks: 6
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 120
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2134994736704635047"]
fetched_at: "2026-12-22T07:33:01.721879+00:00"
---

# emu-mcp

## 出来ること

- READMEでは、MCPクライアントからUnicornベースのCPUエミュレーションを操作し、shellcodeやPE/ELF/Mach-Oを読み込み、単ステップ実行や状態差分の確認、APIスタブ、メモリ解析、Tenet traceの出力を行う機能を説明しています。IDA Pro 9.xプラグインはローカルHTTPブリッジを通じて同じエンジンと連携し、コメントを書き戻すとされています。これらはREADMEに記載された機能説明です。

## 目的・背景

- 逆アセンブルしたコードの動的な挙動を、MCPクライアントやIDA Pro 9.xからエミュレーション環境で調べるためのプロジェクトとしてREADMEに説明されています。READMEにはPEB-walking shellcodeやXORで復号するPEのウォークスルーも掲載されています。

## 依存関係

- READMEによると、パッケージはUnicorn、Capstone、LIEF、MCP SDKをインストールします。

## 実行条件

- Python 3.10以降。READMEにはWindows、Linux、macOS向けの導入例があります。IDA連携にはIDA Pro 9.xプラグインを使用すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、リポジトリをcloneしてプロジェクトディレクトリへ移動し、仮想環境を作成して `python -m pip install .` を実行します。Windows PowerShellでは `py -3.13 -m venv .venv`、`.\.venv\Scripts\python.exe -m pip install .`、`.\.venv\Scripts\emu-mcp.exe --doctor` の例があります。導入後は同じ環境で `emu-mcp --doctor --check-stdio` を実行して依存関係と一時的なstdio接続を確認できます。READMEの説明では、この確認はサーバーを一時起動してping後に終了し、待受ポートやエミュレーションセッションを作成しません。

## 変更履歴

- 2026-12-22: 初回登録

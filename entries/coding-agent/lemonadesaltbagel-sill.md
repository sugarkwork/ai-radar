---
name: "sill"
genre: "coding-agent"
url: "https://github.com/lemonadesaltbagel/sill"
repo: "lemonadesaltbagel/sill"
license: "unknown"
stars: 546
language: "Rust"
created: "2026-10-23"
updated: "2026-11-04"
forks: 103
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 3368
archived: false
flags: ["unverified"]
risk_notes: "README記載のテスト結果と性能値は作者の報告で、独立した再測定や実用環境での再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/Ryrenz/status/2120790213148496219"]
fetched_at: "2026-12-06T02:49:42.900088+00:00"
---

# sill

## 出来ること

- 公式READMEでは、sillはWindows上で動くドロップインの`bash.exe`として説明されている。Claude Code、opencode、Codexへの接続に加え、Codex CLIやGemini CLIなどからMCPサーバーとして利用する方法が記載されている。READMEは、引数・パス・文字コードの扱いや、`make`、`rg`、`ps`などのツールを扱うことを目的として挙げている。

## 目的・背景

- READMEによると、Windowsでエージェントがコマンドを実行する際に、引数の再解釈、Unix形式とWindows形式のパスの混在、非英語テキストの文字化け、コンソールウィンドウ、バックグラウンドサーバー、標準ツールの不足などが問題になる。sillはこれらの境界で起きる問題への対処を目的としている。

## 依存関係

- READMEは、Git、MSYS2、WSLを必要としないと説明している。シェル実装はbrushからフォークしたものとして記載されている。

## 実行条件

- READMEに記載された対象環境はWindows。MCPクライアントでは`bash.exe --mcp`をstdioで起動する方法が示されており、ツール呼び出しの許容時間として最大11分を設定するよう案内されている。PowerShell 5.1のみで起動するハーネスでは、引用符を含む`bash.exe -c`コマンドに問題があるため、MCPサーバーまたはスクリプトファイルを使うようREADMEは案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストーラ手順：1. 最新リリースから`sill-windows-x64.zip`と`install-windows.ps1`を取得する。2. PowerShellで`powershell -ExecutionPolicy Bypass -File install-windows.ps1 -Zip sill-windows-x64.zip -AddToPath -ClaudeCode`を実行する。Scoopを使う場合は、`scoop bucket add sill https://github.com/lemonadesaltbagel/scoop-sill`に続けて` scoop install sill/sill`を実行する方法も記載されている。Codex CLIやGemini CLIのMCP登録には、インストーラの`-Mcp codex,gemini`オプションが案内されている。

## 変更履歴

- 2026-12-06: 初回登録

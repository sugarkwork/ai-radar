---
name: "simbox"
genre: "coding-agent"
url: "https://github.com/anshpay/simbox"
repo: "anshpay/simbox"
license: "MIT"
stars: 3790
language: "Python"
created: "2026-12-08"
updated: "2026-12-27"
forks: 344
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11463
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131822644043661590"]
fetched_at: "2026-12-27T08:55:39.009770+00:00"
---

# simbox

## 出来ること

- 公式READMEによると、Simboxはアプリの状態スナップショット、隔離コピーの作成、HTTP障害注入、データベース差分確認、ルール検証、失敗トレースの縮小、履歴の二分探索を行うCLIと検証エンジンを提供する。MCPサーバーはstdio経由で19個のツールを公開すると説明されている。iOS・Android・macOS向けのシミュレーターやビルド環境、チームのMacとのビルド比較にも対応する構成がREADMEに記載されている。これらはREADMEに記載された機能説明であり、ここでは独立した実機検証を行っていない。

## 目的・背景

- AIコーディングエージェントがバグを再現し、HTTP障害を注入し、SQLite・JSON・plistの状態を比較しながら、iOS・Android・macOSのコードを検証できるようにするツールとして紹介されている。

## 依存関係

- READMEのセットアップ例ではuvとPython 3.12以降を確認する。Linux x86-64・ARM64およびmacOS向けのwheelにはPython CLI、Rust製ネイティブ検証エンジン、MCPサーバーが含まれると説明されている。他のホストではPython CLIのみ。Python-only wheelでネイティブMCPを使う場合は、別途simbox-v2が必要と記載されている。

## 実行条件

- READMEはPython 3.12以降を示し、ネイティブwheelの対象としてLinux x86-64・ARM64（glibc 2.17以降またはmusl 1.1以降）とmacOS（Apple SiliconまたはIntel）を挙げている。MCPサーバーはstdioでエージェントに接続する例があり、Codex CLIでは `codex mcp add simbox -- simbox mcp` を案内している。ローカル検証コマンドとMCPサーバーは通常のユーザー権限で実行され、OSサンドボックスはないとREADMEに注意書きがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのv0.5.0向け例では、まずOS・CPU・Linuxのlibc、uv、Python 3.12以降を確認し、`uv tool install simbox==0.5.0` でインストールする。`simbox help` にネイティブコマンドがある場合は、Codex CLIで `codex mcp add simbox -- simbox mcp` を実行してMCPサーバーを登録し、README記載の19ツールが見えるか確認する。READMEはさらに、一時フォルダーで `simbox init-spec` と `simbox verify --spec example.simspec --world example.simspec.world --json` を使うオフライン確認例を掲載している。インストール先のwheelが利用可能かなど、手順の実行結果は確認していない。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Kiln"
genre: "mcp-server"
url: "https://github.com/codeofaxel/Kiln"
repo: "codeofaxel/Kiln"
license: "AGPL-3.0"
stars: 320
language: "Python"
created: "2026-02-10"
updated: "2026-12-24"
forks: 38
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 107559
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/menrva33/status/2133129338614616170"]
fetched_at: "2026-12-26T07:19:52.098988+00:00"
---

# Kiln

## 出来ること

- 公式READMEによると、AIアプリから文章、写真、スケッチ、CADファイル、既存モデルをもとに部品を設計し、オーバーハング、薄い壁、プリンタのベッドへの収まり、対応できない素材などを印刷前に確認できます。ローカルプリンタへの出力や、プリント業者への見積もり依頼にも対応すると説明されています。これらはREADMEに記載された機能説明で、個別環境での動作を独立に確認した結果ではありません。

## 目的・背景

- AIエージェントから3Dプリント用の部品を設計、検査、出力するMCPサーバーとして公開されています。READMEでは、部品の版を保存して比較・復元する機能も説明されています。

## 依存関係

- ローカルで利用する場合、READMEの手順ではOpenSCADとスライサー（PrusaSlicer、OrcaSlicer、Bambu Studio、Creality Printのいずれか）が案内されています。プリンタへの接続方法やアプリによって必要条件が異なります。

## 実行条件

- README記載のPython導入方法はPython 3.11以降です。MacまたはLinuxではインストール用シェルコマンド、WindowsではPowerShellコマンドが案内されています。ChatGPT、Claudeなど一部の対応アプリでは、インストールなしのオンライン利用も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startでは、Mac/Linuxで `curl -fsSL https://www.kiln3d.com/install.sh | sh`、WindowsでPowerShellに `irm https://www.kiln3d.com/install.ps1 | iex` を入力して導入し、AIアプリを再起動して依頼する手順が示されています。ローカルプリンタで印刷する場合は、プリンタの追加とスライサーの用意も必要です。

## 変更履歴

- 2026-12-26: 初回登録

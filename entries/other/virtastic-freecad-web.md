---
name: "freecad-web"
genre: "other"
url: "https://github.com/Virtastic/freecad-web"
repo: "Virtastic/freecad-web"
license: "LGPL-2.1"
stars: 76
language: "Python"
created: "2026-07-02"
updated: "2026-12-23"
forks: 10
open_issues: 7
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 25
size_kb: 9319
archived: false
flags: ["unverified"]
risk_notes: "機能・対応状況・精度の説明はリポジトリREADMEに記載された作者側の報告であり、独立検証ではない。共有セッションを有効にすると共有文書はディスク上に暗号化されず保存されるとREADMEに記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136836061313847656"]
fetched_at: "2026-12-26T18:39:26.064864+00:00"
---

# freecad-web

## 出来ること

- READMEはFreeCAD 1.1.3をWebAssemblyとしてブラウザー内で実行する構成と説明している。作者の説明では、FreeCADのワークベンチ、OCCT形状カーネル、CPythonとPythonワークベンチを含む。READMEの機能一覧にはモデリング、FEM、ファイル入出力、Addon Manager、ブラウザー内自動保存がある。

## 目的・背景

- FreeCADをインストールせず、ブラウザーのタブ内で実行することを目指すプロジェクト。FreeCAD本体の公式プロジェクトとは提携・承認関係にないとREADMEに明記されている。

## 依存関係

- セルフホスト実行に必要なものとしてREADMEはDockerを挙げている。共有セッションとMCPエンドポイントは任意で、`--share`またはComposeの`share`プロファイルで起動する。

## 実行条件

- READMEはChromeまたはEdge 137以降、Firefox 153以降を案内し、エンジン起動にはsecure contextが必要なためlocalhostまたはHTTPSリバースプロキシ経由を指定している。通常のLAN IP上のHTTPでは利用しないよう案内。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux等ではREADME記載の手順で `curl -fsSLO https://github.com/Virtastic/freecad-web/releases/latest/download/setup.sh` を取得し、`sh setup.sh` を実行する。Windows PowerShellでは `irm https://github.com/Virtastic/freecad-web/releases/latest/download/setup.ps1 -OutFile setup.ps1` の後、`.\setup.ps1` を実行する。起動後、README指定のブラウザーでlocalhostを開く。

## 変更履歴

- 2026-12-26: 初回登録

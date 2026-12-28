---
name: "MuseNeon"
genre: "mcp-server"
url: "https://github.com/reblox01/MuseNeon"
repo: "reblox01/MuseNeon"
license: "MIT"
language: "Python"
created: "2026-11-07"
updated: "2026-11-07"
forks: 0
open_issues: 0
commit_cadence: "monthly"
size_kb: 1789
archived: false
flags: ["unverified"]
risk_notes: "READMEの「verified live」および実プロジェクト作成は作者の報告で、独立した動作確認ではない。手元での導入・再現性は未確認。"
stars: 1
commits_30d: 0
commits_90d: 25
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:18.325174+00:00"
---

# MuseNeon

## 出来ること

- Neonアカウントのプロジェクト、ブランチ、データベース、ロールを一覧・作成・削除し、Postgresクライアント用の接続文字列を取得する。SQL実行機能はなく、DB内のSQLは通常のPostgresドライバー等で実行する。READMEによると、読み取りは承認不要で、作成・削除は対象を明示した都度の承認が必要。

## 目的・背景

- MuseからNeonの管理APIを操作し、データベースの準備と接続情報取得を行うためのMuseネイティブコネクター。

## 依存関係

- Neon APIキーとNeonアカウントが必要。アプリからSQLを実行する場合は別途Postgresワイヤープロトコル対応ドライバー（README例ではpsycopg）を利用する。

## 実行条件

- Muse.aiでは端末のターミナルを使わず、Museにリポジトリと版を指定してインストールを依頼し、MuseのセキュアフローでNeon APIキーを接続する。ローカル環境ではターミナルとworkspaceフォルダーを使い、リリースzipを展開して `./scripts/install.sh` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: Museに `Install MuseNeon v0.1.1 from https://github.com/reblox01/MuseNeon` と依頼し、MuseのセキュアフローでNeon APIキーを接続する。`list-projects` で確認する。ローカル導入はv0.1.1のリリースzipを展開し、workspace内で `./scripts/install.sh` を実行してからキーを接続し、同じく `list-projects` を確認する。

## 変更履歴

- 2026-12-28: 初回登録

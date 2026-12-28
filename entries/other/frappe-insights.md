---
name: "Frappe Insights"
genre: "other"
url: "https://github.com/frappe/insights"
repo: "frappe/insights"
license: "AGPL-3.0"
stars: 1071
language: "Python"
created: "2022-06-29"
updated: "2026-12-26"
forks: 564
open_issues: 160
commits_30d: 98
commit_cadence: "daily"
commits_90d: 100
size_kb: 62104
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137506093479899398"]
fetched_at: "2026-12-28T12:52:16.482049+00:00"
---

# Frappe Insights

## 出来ること

- 複数のデータベース、ファイル、スプレッドシートを接続し、SQLを書かずにテーブル選択、結合、フィルター、計算を組み合わせてクエリを作成できます。クエリ結果をチャートやグラフで可視化し、ドラッグ＆ドロップでダッシュボードを作成できます。READMEはMySQL、PostgreSQL、DuckDB、BigQueryを現時点の対応データベースとして挙げています。

## 目的・背景

- Frappe Frameworkで作ったアプリや構造化データから情報を取り出す際、レポート作成にSQL知識が必要だったため、チーム内の利用者がレポートとダッシュボードを作りやすくする目的で開発されたとREADMEに記載されています。

## 依存関係

- READMEの「Under the Hood」ではFrappe Framework、Frappe UI、Ibis、Apache eChartsを構成要素として挙げています。開発セットアップにはDocker、docker-compose、Git、またはFrappe benchとYarnを使う手順があります。

## 実行条件

- README記載の互換性表では、mainはFrappe Framework 15、Node 18、Python 3.10、version-3はFramework 15/16、Node 18/24、Python 3.10/3.14、developはFramework develop、Node 24、Python 3.14の組み合わせを検証対象としています。開発用Docker手順とbenchを使うローカル手順、本番用セルフホスト手順が掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 本番セルフホストは、README記載の手順に従い `wget https://frappe.io/easy-install.py` でインストーラーを取得し、`python3 ./easy-install.py deploy` にプロジェクト名、メール、`ghcr.io/frappe/insights` のイメージ、`stable` バージョン、アプリ名、サイト名を指定して実行します。続けて `docker compose -p insights_prod_setup exec backend bench set-config -g server_script_enabled 1` を実行し、指定したサイトをブラウザーで開きます。

## 変更履歴

- 2026-12-28: 初回登録

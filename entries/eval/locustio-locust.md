---
name: "Locust"
genre: "eval"
url: "https://github.com/locustio/locust"
repo: "locustio/locust"
license: "MIT"
stars: 28376
language: "Python"
created: "2011-02-17"
updated: "2026-12-26"
forks: 3322
open_issues: 51
commits_30d: 76
commit_cadence: "daily"
commits_90d: 100
size_kb: 41053
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136865371554754908"]
fetched_at: "2026-12-27T03:13:08.392361+00:00"
---

# Locust

## 出来ること

- PythonコードでHTTPやその他のプロトコル向けの負荷テストを定義・実行できる。コマンドラインまたはWeb UIから実行でき、スループット、応答時間、エラーをリアルタイム表示または後で分析するために出力できる。分散実行にも対応するとREADMEに記載されている。

## 目的・背景

- アプリケーションやサービスの負荷・性能テストに使うツール。READMEは、Pythonの通常の構文でユーザーシナリオを記述でき、HTTP以外のシステムやプロトコルもクライアントを用意してテストできると説明している。

## 依存関係

- READMEではLocustがgeventを使うイベント駆動型であること、およびテストで通常のPythonライブラリを利用できることを説明している。具体的なインストール依存一覧は添付READMEに記載がない。

## 実行条件

- Pythonでテストシナリオを記述し、コマンドラインまたはWeb UIから実行する。UIなしでの実行も可能。READMEには対応Python版やOSの具体的な一覧は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、`HttpUser`、`task`、`between`を`locust`からimportし、`HttpUser`を継承したクラスに`wait_time`と`@task`付きの処理を定義する。例ではログインPOSTや複数のGETリクエストを記述している。実行コマンドの具体例は添付READMEにない。

## 変更履歴

- 2026-12-27: 初回登録

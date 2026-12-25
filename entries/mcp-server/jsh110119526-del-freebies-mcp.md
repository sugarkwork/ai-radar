---
name: "Freebies MCP"
genre: "mcp-server"
url: "https://github.com/jsh110119526-del/freebies-mcp"
flags: ["unverified"]
risk_notes: "スタンドアロン版の同梱データは2026年12月10日時点のスナップショット。最新情報には稼働中の収集システムとの接続が必要。投稿にあるカード要否・中国国内での利用可否はREADMEではタグとして説明されており、専用フィルターや現在の利用資格は確認できない。"
repo: "jsh110119526-del/freebies-mcp"
stars: 0
forks: 0
open_issues: 0
size_kb: 22
language: "Python"
created: "2026-12-10"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/KAIBLUEXK/status/2133775386077221236"]
fetched_at: "2026-12-25T03:27:29.966776+00:00"
---

# Freebies MCP

## 出来ること

- MCP経由でコンテスト、GPU、AI API枠、クラウド無料枠の情報を参照する。list_opportunitiesでカテゴリ・タグ・期限・検索語を組み合わせて絞り込み、get_alertsで直近のアラート、draft_entryで中国語の応募下書き、get_statsで件数や更新日時を取得する。

## 目的・背景

- 学生や個人開発者が複数の情報源にある期限、応募資格、無料枠の情報をAIエージェントから参照できるようにする。READMEによると、収集システムのJSON・Markdown出力をMCPサーバーが読み取る構成。

## 依存関係

- Python 3.10以上。READMEでは標準ライブラリのみを使用すると説明されている。収集システムがない場合も同梱のsample_dataを利用できる。

## 実行条件

- 標準入出力を使うJSON-RPCサーバー。作者はWindowsとPython 3.14でテストしたと記載。データ参照先はFREEBIES_DATA_DIR、隣接する収集システムのoutput、同梱sample_dataの順に選択される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで `python mcp_server.py` を実行する。Windowsのランチャーを使う場合は `py mcp_server.py`。READMEのmcpServers設定例にスクリプトの絶対パスを指定してクライアントへ登録する。動作確認手順として `py tests/test_mcp.py` が記載されている。

## 変更履歴

- 2026-12-25: 初回登録

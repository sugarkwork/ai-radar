---
name: "Muse China Shopping"
genre: "mcp-server"
url: "https://github.com/uuuuuuu33/muse-china-shopping"
repo: "uuuuuuu33/muse-china-shopping"
license: "MIT"
stars: 3
language: "Python"
created: "2026-11-29"
updated: "2026-11-29"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 26
archived: false
flags: ["unverified"]
risk_notes: "海纳 API の無料枠・1日あたりの呼び出し上限・審査条件、およびREADME記載の実呼び出し結果は、添付README内の記述として確認したもので、公式資料や独立した実測では未確認。超過後の料金はREADMEでも未公開とされている。商品データの再配布条件もREADMEによれば公開ページで確認できていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/JasperDai999/status/2137521941821235318"]
fetched_at: "2026-12-28T14:34:39.623067+00:00"
---

# Muse China Shopping

## 出来ること

- READMEによると、Museから海纳 MCP Serverを通じて淘宝・京东・拼多多の商品を検索し、価格比較、商品パラメーター・レビュー・SKU情報の取得などを行う構成です。リポジトリにはMuseカスタムコネクター、買い物アシスタントSkill、MCP設定テンプレートが含まれます。

## 目的・背景

- 作者は、Museで中国大陸ECの商品データを扱う接続手順を再利用できる形にまとめたコミュニティ製パッケージと説明しています。Meta、Muse、海纳、各EC事業者の公式プロジェクトではなく、READMEでは公開商品データの読み取り用途とされ、ログイン・注文・支払いは行わない構成です。

## 依存関係

- READMEの手順では海纳开放平台のAPI Keyと、Museのカスタムコネクター／Skill機能を使います。付属クライアントはPython 3で実行する例が示され、MCP Streamable HTTPを利用します。Muse側のdynamic_credentialsインポート先はパッケージに含まれず、Museの接続環境に依存します。

## 実行条件

- READMEの記載では、海纳开放平台でAPI Keyを申請し、対象MCP機能を有効化してから、コネクターとSkillを指定のworkspace配下へ配置します。認証情報はMuseの安全な認証情報フローに保存し、付属Pythonクライアントのlist-toolsで接続を確認します。READMEには開発Keyの1日1000回という上限が記載されていますが、公式資料との照合は未実施です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の海纳开放平台でAPI Keyを取得し、MCP機能を有効化する。2. `connectors/custom.zhidemai-haina/`を`~/workspace/custom-connectors/`へ、ルートの`SKILL.md`と`skill.yaml`を`~/workspace/custom-skills/china-shopping-assistant/`へ配置する。3. Keyをファイルやチャットへ書かず、Museの`credentials.request_api_access`で保存する。4. `python3 ~/workspace/custom-connectors/custom.zhidemai-haina/bin/client.py list-tools`を実行し、ツール一覧を確認する。これはREADME掲載手順であり、本レビューでは実行していません。

## 変更履歴

- 2026-12-28: 初回登録

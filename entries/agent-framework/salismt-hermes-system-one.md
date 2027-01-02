---
name: "system-one"
genre: "agent-framework"
url: "https://github.com/salismt/hermes-system-one"
repo: "salismt/hermes-system-one"
license: "unknown"
stars: 4
language: "Python"
created: "2026-11-17"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 639
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応モデル・条件は独立検証していない。READMEに明記された依存条件はHermes 0.23以降、追加依存なし（Python標準ライブラリのみ）。ライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2129931623193805293"]
fetched_at: "2027-01-02T11:33:04.535779+00:00"
---

# system-one

## 出来ること

- Hermes Agentから`system_one`ツールを使い、`state`と型付き`questions`をSystem One判断モデルへ送る。READMEではjev、Liquid、Upstage、Azure、Ollama、local self-hosted、customの7 providerを記載し、providerとmodel_nameを設定で切り替えられるとしている。各providerの回答はそのまま返す。モデルごとの質問型・上限チェック、USD建ての合計・日次・呼び出し単位の支出上限、ローカルSQLiteへの利用記録、キーの送信先制限も説明されている。これらの機能説明はREADME記載であり、独立検証結果ではない。

## 目的・背景

- System One形式の判断モデルは共通の`POST /v1/systemone`契約を使う一方、SDK、ホスト、認証ヘッダー、モデル名、制限がproviderごとに異なるとREADMEは説明する。本リポジトリはHermes Agentから共通ツールで利用し、providerを設定として切り替えることを目的としている。

## 依存関係

- README記載ではHermes 0.23以降が必要。プラグインのクライアントはPython標準ライブラリのみを使い、追加依存はない。ローカルモデル利用には別途Ollamaまたはllama.cpp等の実行環境が必要と記載されている。

## 実行条件

- READMEのインストール手順は`hermes plugins install salismt/hermes-system-one`、続けて`hermes plugins enable system-one`。providerを選択し、ホスト型providerでは対応するAPIキーを設定する。Ollamaとlocal providerはローカルまたはセルフホストのSystem Oneエンドポイントを使う。具体的なOS対応範囲は添付READMEの確認範囲では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermes 0.23以降で`hermes plugins install salismt/hermes-system-one`を実行する。
2. `hermes plugins enable system-one`を実行する。
3. READMEに記載の設定キー`plugins.entries.system-one.settings.provider`と`model_name`でprovider・モデルを選ぶ。必要なホスト型providerでは、そのprovider用のAPIキーも設定する。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "hermes-local-rig-accounting"
genre: "agent-framework"
url: "https://github.com/GumbyEnder/hermes-local-rig-accounting"
repo: "GumbyEnder/hermes-local-rig-accounting"
license: "MIT"
stars: 29
language: "Python"
created: "2026-04-24"
updated: "2026-12-01"
forks: 1
open_issues: 14
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 786
archived: false
flags: ["unverified"]
risk_notes: "READMEは算出値の実用性・再現性を独立検証した資料ではない。READMEに記載された「コストデータはローカルに留まり、外部通信・テレメトリなし」という説明も独立確認されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132324743885848884"]
fetched_at: "2026-12-26T21:57:24.117213+00:00"
---

# hermes-local-rig-accounting

## 出来ること

- READMEによると、このHermes AgentプラグインはローカルLLM推論のトークン数を追跡し、設定したハードウェア費用・耐用年数・平均消費電力・地域の電気料金と、ベンチマークで得るTPSから推定コストを表示します。`/rig-benchmark`、`/rig-summary`、`/rig-cost`、`/rig-rates`、`/rig-submit`と、`rig_cost`等のLLMツールを案内しています。対象はREADME記載のローカルプロバイダーで、クラウドAPI呼び出しは無視すると説明されています。

## 目的・背景

- READMEは、ローカル推論にも電気代・ハードウェア減価・機会費用があるとして、ローカル推論のコストをクラウド料金と並べて判断材料にする目的を説明しています。

## 依存関係

- README記載の導入にはHermesの`hermes plugins install`コマンドを使います。ベンチマーク送信は`auto_submit: true`かつ`gh auth`が利用可能な場合に自動送信され、手動送信にもGitHub CLI認証が必要と記載されています。Python依存パッケージはREADMEに列挙されていません。

## 実行条件

- Hermes Agent環境でプラグインを有効にし、`config.yaml`にハードウェア費用、耐用年数、平均電力、電気料金などを設定します。`/rig-benchmark <モデル名>`を先に実行してTPSを測定する手順です。複数マシンでは`rigs`一覧と`hostname`を設定すると、ホスト名に合うプロファイルを選ぶとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `hermes plugins install GumbyEnder/hermes-local-rig-accounting`で導入する。2. README例に従い`config.yaml`でプラグインを有効化し、`local_rig`の費用・耐用年数・電力・電気料金を設定する。3. `/rig-benchmark qwen3.5-9b`のように対象モデルをベンチマークする。4. `/rig-summary`または`/rig-cost`で推定値を確認する。READMEは費用を減価償却と電力の時間当たり費用からTPSで割り、100万トークン当たりに換算する式を示しています。

## 変更履歴

- 2026-12-26: 初回登録

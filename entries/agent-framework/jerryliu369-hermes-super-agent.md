---
name: "Hermes Super Agent"
genre: "agent-framework"
url: "https://github.com/JerryLiu369/hermes-super-agent"
repo: "JerryLiu369/hermes-super-agent"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはMITNC-1.0を示していますが、ライセンス本文が確認できていないため、利用条件の詳細は不明です。 GitHub APIでライセンスを確認できていません。"
stars: 14
forks: 1
open_issues: 3
size_kb: 4553
language: "Python"
created: "2026-11-03"
updated: "2026-12-20"
archived: false
commits_30d: 6
commits_90d: 73
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123265032553124275"]
fetched_at: "2026-12-24T18:28:43.296100+00:00"
---

# Hermes Super Agent

## 出来ること

- READMEの説明では、Hermes Agent内で動くプラグインとして、メインエージェントがチャットに応答できる状態を保ちながら、時間のかかる作業をサブエージェントへ委譲します。委譲結果はメインエージェントが確認して利用者に伝え、記録します。READMEは、追加のLLM呼び出しや外部デーモンを使わず、チャットへ直接書き込むのはメインエージェントのみと説明しています。これらは作者の説明で、独立した動作確認はしていません。

## 目的・背景

- 作者は、長い作業でチャット応答が止まる、サブエージェントに会話の背景が伝わらない、完了報告の検証が不十分になる、結果が埋もれる、再起動後に作業記録が残らないといった課題への対処を目的として挙げています。

## 依存関係

- READMEによると、Hermes Agentのプロセス内でPythonフックと`tool_execution`ミドルウェアとして動作し、タスク台帳にローカルSQLiteを使います。外部デーモンや監視プロセスは不要と説明されています。

## 実行条件

- READMEはPython 3.10以上を表示し、Hermes Agentのプラグインとしてインストール・有効化する手順を掲載しています。設定例では`delegation.gateway_mode: background`などを指定し、変更後にgatewayを再起動します。対応OSなど、README抜粋に記載のない条件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドでインストールして有効化します。

```bash
hermes plugins install JerryLiu369/hermes-super-agent/super-agent
hermes plugins enable super-agent
```

READMEはバックグラウンド委譲のため`delegation.gateway_mode: background`を勧め、設定変更後にgatewayを再起動するよう案内しています。

## 変更履歴

- 2026-12-24: 初回登録

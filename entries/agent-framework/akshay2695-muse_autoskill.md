---
name: "MUSE-Autoskill"
genre: "agent-framework"
url: "https://github.com/Akshay2695/muse_autoskill"
repo: "Akshay2695/muse_autoskill"
license: "unknown"
stars: 43
language: "Python"
created: "2026-05-28"
updated: "2026-06-13"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 148
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2138078365261402342"]
fetched_at: "2026-12-31T20:49:06.215350+00:00"
---

# MUSE-Autoskill

## 出来ること

- 公式READMEによると、MUSE-AutoskillはGPT-4oエージェントを継続学習ループで包むPythonフレームワーク。タスクに合う既存スキルを探して実行し、該当スキルがなければLLMで新しいスキルを生成してDockerサンドボックス内で評価してから登録する。また、セッション間で長期メモリを保持し、失敗したスキルの改善、類似スキルの統合、利用されないスキルの整理を行うと説明されている。これらはREADME上の説明で、独立した動作確認は未実施。

## 目的・背景

- READMEは、タスクごとに推論をやり直す従来型エージェントに対し、検証済みスキルの再利用とセッションをまたぐ記憶、失敗したスキルの改善を目指すとしている。

## 依存関係

- README記載の依存はPython 3.9以上、openai >= 1.0、pyyaml。スキル作成・評価にはDockerが必要で、純粋な推論には不要とされる。

## 実行条件

- READMEのCLI手順では、依存関係を`pip install -r requirements.txt`で導入し、`OPENAI_API_KEY`を設定して`python -m muse_autoskill "タスク"`を実行する。セッション再開には`--resume <session-id>`を使う。Docker利用時はイメージをビルドしてから`docker compose run --rm agent`でタスクを実行し、データは名前付きボリュームに保持すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、`pip install -r requirements.txt`で依存を導入し、`OPENAI_API_KEY`を設定して`python -m muse_autoskill "実行したいタスク"`を起動する。スキル作成・評価を使う場合はDockerを起動しておく。

## 変更履歴

- 2026-12-31: 初回登録

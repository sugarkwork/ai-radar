---
name: "pi-extensions"
genre: "coding-agent"
url: "https://github.com/tmustier/pi-extensions"
repo: "tmustier/pi-extensions"
license: "MIT"
stars: 513
language: "TypeScript"
created: "2026-01-06"
updated: "2026-12-21"
forks: 63
open_issues: 21
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 94
size_kb: 13829
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130920617876562180"]
fetched_at: "2026-12-28T05:21:47.751500+00:00"
---

# pi-extensions

## 出来ること

- Pi coding agent向けの拡張例を収録。READMEには、ターミナル内ファイルブラウザー、並行セッションの状態表示、長時間タスク実行、モデル別ガイダンス切替、利用量統計、貼り付けテキスト編集、応答中コードの選択・コピー・挿入・実行、離席中のセッション要約、ミニゲームが記載されている。Pi拡張の選択肢を案内するAgent Skillと、長時間開発ループ向けAgent Skillも含む。

## 目的・背景

- 作者は、Pi向けに初めて作成した拡張の例であり、Piでできることの着想を得るためのものとREADMEで説明している。

## 依存関係

- READMEではPi coding agent向けの拡張として説明されている。個々の拡張の追加条件や依存関係は各拡張のREADMEを参照するよう案内されている。

## 実行条件

- READMEはPi 1.5以降の起動時更新通知について説明している。各拡張の対応条件やOS要件は、このREADMEには記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piのパッケージマネージャーで `pi install git:github.com/tmustier/pi-extensions` を実行する手順がREADMEに記載されている。拡張の一部だけを有効化する場合は `~/.pi/agent/settings.json` の `packages` に `extensions` を指定する例がある。ローカルクローンを使う場合は `extensions` 設定に各拡張のパスを追加する。agent-guidanceには追加で `./setup.sh` を実行する案内がある。

## 変更履歴

- 2026-12-28: 初回登録

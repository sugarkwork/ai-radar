---
name: "Agent Rule Check"
genre: "coding-agent"
url: "https://github.com/itsdways/agent-rule-check"
repo: "itsdways/agent-rule-check"
stars: 0
forks: 0
open_issues: 0
size_kb: 19
language: "Python"
created: "2026-12-29"
updated: "2026-12-31"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:55:08.494923+00:00"
---

# Agent Rule Check

## 出来ること

- Gitの変更パスが指定した許可範囲に収まっているか確認する。ステージ済み・未ステージ・非無視の未追跡パスを検査し、JSON形式の出力にも対応する。

## 目的・背景

- READMEでは、エージェントが依頼範囲外を編集したまま報告する事例などを背景として挙げている。このツールが確認するのは変更パスという観測可能な結果であり、モデルが受け取った指示や逸脱の理由は判定しない。

## 依存関係

- Node.js 18以上とGitが必要。追加の依存関係やプロジェクト設定コマンドは不要とREADMEに記載されている。

## 実行条件

- 変更開始前に作業ツリーをクリーンにし、編集後、コミット前に実行する。パス指定はGitリポジトリルートからの相対パスで、区切りにはスラッシュを使う。globは展開されない。終了コードは0が合格、1が範囲違反または必須変更の欠如、2が不正な使用法・Gitエラー・不正なUTF-8パス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例: `node /path/to/agent-rule-check/check.mjs --repo /path/to/project --allow src/ --allow README.md --json`。`--allow`は複数指定できる。`--require README.md`を追加すると、その許可ルールに一致する変更が少なくとも1つあることも確認する。

## 変更履歴

- 2027-01-01: 初回登録

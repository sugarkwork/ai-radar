---
name: "Undoodle"
genre: "prompt-design"
url: "https://github.com/kevintngo/undoodle"
repo: "kevintngo/undoodle"
license: "MIT"
language: "unknown"
created: "2026-12-31"
updated: "2026-12-31"
forks: 8
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 37366
archived: false
flags: ["unverified"]
risk_notes: "README記載の効果は作者の説明と作例に基づき、独立した再現性・実用性は未確認。"
stars: 62
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138862792828436924"]
fetched_at: "2027-01-01T13:11:30.410766+00:00"
---

# Undoodle

## 出来ること

- Claudeがイラスト、アイコン、ゲームアートの題材を選ぶ際、依頼内容に合わせながら、過去に描いた題材や選びがちなモチーフを避けるよう誘導するスキル。ユーザーが明示した題材は優先するとREADMEに記載。

## 目的・背景

- READMEでは、Claudeが自由に題材を選ぶと灯台、蛾、キノコ、タコなどに偏る傾向を扱うとしている。作者はClaudeに1,000点を描かせて好みの順に並べ、以前のセットと合わせた1,520題材のリストを用意したと説明している。比較作例も掲載されているが、効果の独立検証は未確認。

## 依存関係

- Claude CodeまたはClaudeアプリでの利用方法がREADMEに記載されている。追加依存関係はREADMEに記載なし。

## 実行条件

- Claude CodeではGitHubリポジトリをcloneし、`skills/undoodle`を`~/.claude/skills/`へコピーする。Claudeアプリでは同フォルダをzipにして、スキル管理画面からアップロードする。Claude Codeでは自動適用のほか、`/undoodle`で呼び出せるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeの場合：`git clone https://github.com/kevintngo/undoodle.git`、`mkdir -p ~/.claude/skills`、`cp -r undoodle/skills/undoodle ~/.claude/skills/`を実行する。Claudeアプリの場合：`skills/undoodle`をzipにしてスキル管理画面からアップロードする。

## 変更履歴

- 2027-01-01: 初回登録

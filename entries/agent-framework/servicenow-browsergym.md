---
name: "BrowserGym"
genre: "agent-framework"
url: "https://github.com/ServiceNow/BrowserGym"
repo: "ServiceNow/BrowserGym"
license: "unknown"
stars: 1469
language: "Python"
created: "2024-02-07"
updated: "2026-12-18"
forks: 231
open_issues: 60
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 19
size_kb: 1724
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137239839183458499"]
fetched_at: "2026-12-28T00:07:11.657128+00:00"
---

# BrowserGym

## 出来ること

- Gymnasium環境としてブラウザタスクを実行し、エージェントの行動ループを組める。READMEにはMiniWoB、WebArena、VisualWebArena、WorkArenaなど複数ベンチマークの利用例がある。新しいベンチマークは`AbstractBrowserTask`を継承して追加できると説明されている。

## 目的・背景

- Webエージェント研究を進めるための、使いやすく拡張可能なフレームワークとして案内されている。READMEは消費者向け製品ではないと明記している。

## 依存関係

- README記載の導入手順は`pip install browsergym`の後に`playwright install chromium`を実行する。ベンチマークごとに追加のセットアップが必要な場合がある。

## 実行条件

- PythonからGymnasium環境を作成して利用する例が掲載されている。READMEにOS別の対応条件は見当たらず、個別ベンチマークの追加要件はそれぞれの資料を確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install browsergym`、続けて`playwright install chromium`を実行する。Pythonで`import gymnasium as gym`と`import browsergym.core`を行い、`gym.make("browsergym/openended", task_kwargs={"start_url": "https://www.google.com/"})`で環境を作成する。ベンチマークを使う場合は該当パッケージと個別セットアップ手順を選ぶ。

## 変更履歴

- 2026-12-28: 初回登録

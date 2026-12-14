---
name: "SuperARIS"
genre: "agent-framework"
url: "https://github.com/wanshuiyin/SuperARIS"
repo: "wanshuiyin/SuperARIS"
license: "MIT"
stars: 259
language: "Python"
created: "2026-11-08"
updated: "2026-12-03"
forks: 17
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 91
size_kb: 18669
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/NFT_Chen/status/2121520579304206443"]
fetched_at: "2026-12-14T05:56:09.250735+00:00"
---

# SuperARIS

## 出来ること

- 研究目標を主エージェントと相談し、持続するエージェントチームを作って作業を分担できます。主エージェントが結果を確認し、次に行う作業を記録します。利用者は各メンバーのセッションに参加して議論や下書きを進められます。READMEでは、Codexが実験実装や証拠の確認を、Geminiが議論や論文執筆を担う例を説明しています。これらはREADMEの説明であり、独立した性能評価ではありません。

## 目的・背景

- ARISの研究ワークフローとプロジェクトの文脈を各役割に持たせ、チームが同一プロジェクト内で作業し、後から参照できる記録を残すことを目的としています。

## 依存関係

- Python 3.10以上、Git、pipx、および選択したエージェントCLI（codex、claude、agy）が必要です。利用するエージェントのモデルアクセス設定も事前に用意します。

## 実行条件

- README記載のクイックスタートでは、必要な環境を用意して `pipx install "git+https://github.com/wanshuiyin/SuperARIS.git"` を実行し、続けて `superaris` を起動します。ウィザードで言語、プロジェクト、ワークベンチ、チーム、モデルを選択します。READMEはPython 3.10以上を要件としており、OS条件はこのクイックスタートの記載範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上、Git、pipxを用意し、利用するエージェントCLIとモデルアクセスを設定します。
2. `pipx install "git+https://github.com/wanshuiyin/SuperARIS.git"` を実行します。
3. `superaris` を起動し、言語、プロジェクト、ワークベンチ、チーム、モデルを選びます。
この手順は公式READMEに記載されています。実用性や再現性は独立検証されていません。

## 変更履歴

- 2026-12-14: 初回登録

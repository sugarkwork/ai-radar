---
name: "2265 — RGB制御器とMuJoCo評価ベンチマーク"
genre: "eval"
url: "https://github.com/brian-muen/2265"
repo: "brian-muen/2265"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 7902
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "main.pyの本体はzlib圧縮データに格納され、起動時にexecで実行される。コードを静的に確認した範囲では展開後の処理を判読できず、安全性を評価できない。 投稿者は99.94%（3,498/3,500）と報告しているが、独立した再測定は未確認。main.pyは圧縮データを展開してexecで実行する難読化形式で、展開後のコードの安全性は未確認。リポジトリにライセンス表示が見当たらず、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2138247316649996664"]
fetched_at: "2026-12-31T18:25:24Z"
---

# 2265 — RGB制御器とMuJoCo評価ベンチマーク

## 出来ること

- リポジトリの説明では、Dual AgileX PiPERの5つの操作タスク向けRGB制御器とMuJoCo評価ベンチマークを提供します。作者の投稿では、カメラ画像のみを入力し、タスク名やシミュレーション状態を入力に使わない制御器だと説明されています。

## 目的・背景

- Heuristic Learningのコミュニティ課題に対する提出物として公開されたコードです。課題の主催者による評価結果や投稿者自身の成功率報告は、リポジトリのコードから独立に検証された実測値とは区別して扱います。

## 依存関係

- pyproject.tomlにはPython 3.12以上、mujoco==4.2.0、numpy==2.6.0が記載されています。動画用の任意依存としてPillowが指定されています。

## 実行条件

- Python 3.12以上が必要とされています。具体的なOS対応、GPU要件、実機での利用可否は確認できません。ライセンスも確認できません。main.pyは圧縮データを展開して実行するため、内容を確認できないまま実行しないでください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubリポジトリでREADMEとpyproject.tomlを確認してください。READMEはXの投稿へのリンクのみで、再現手順は掲載されていません。実行方法やベンチマークの再現条件は、リポジトリ内の資料から確認できた範囲では不明です。

## 変更履歴

- 2026-12-31: 初回登録

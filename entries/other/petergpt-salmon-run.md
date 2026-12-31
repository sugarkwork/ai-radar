---
name: "Salmon Run"
genre: "other"
url: "https://github.com/petergpt/salmon-run"
flags: ["unverified"]
risk_notes: "投稿が述べる motion.js の値（4.72,11.23から1.5,3）への変更と、ゲーム挙動への効果は添付READMEに記載がなく未確認。"
repo: "petergpt/salmon-run"
stars: 49
forks: 4
open_issues: 0
size_kb: 37288
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:14:21.833156+00:00"
---

# Salmon Run

## 出来ること

- READMEによると、ブラウザーで遊べるゲーム。ドラッグまたはWASDで操縦し、Shiftでスプリント、Eで潜水、Spaceで跳躍する。Quality設定ではAuto、Smooth、Fullを選べる。

## 目的・背景

- READMEには、川を遡るサケの切り身を描いたAI画像をきっかけに、プレイヤーが切り身になるゲームを作ったとある。

## 依存関係

- READMEには、パッケージやAPIキーは不要とある。

## 実行条件

- README記載のローカル実行条件はPython 3.9以降と、ハードウェアアクセラレーションを有効にしたWebGPU対応ブラウザー。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/petergpt/salmon-run.git`、`cd salmon-run`、`python3 serve.py` の順に実行し、ブラウザーでローカルサーバーを開く。ソースを編集して更新でき、`python3 build.py` で `dist/` に静的サイトを作成できる。

## 変更履歴

- 2026-12-31: 初回登録

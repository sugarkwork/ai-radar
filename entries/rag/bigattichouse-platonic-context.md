---
name: "Platonic-Context"
genre: "rag"
url: "https://github.com/bigattichouse/Platonic-Context"
repo: "bigattichouse/Platonic-Context"
stars: 19
forks: 4
open_issues: 0
size_kb: 474
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2138034085918367762"]
fetched_at: "2026-12-30T00:00:52.817412+00:00"
---

# Platonic-Context

## 出来ること

- 固定した因果言語モデルの初期〜中間層のトークン状態を使い、意味に基づく検索を試す研究用コード。READMEは、別モデルからのインデックス検索や、大きなモデルのインデックスを小さなモデルの読み取りに利用する方法も説明している。

## 目的・背景

- 小規模言語モデルに長期記憶を与える実験。作者は特定のテストで検索と回答の結果を報告しているが、README自身が小規模モデル、単一シード、合成テストベッドという制約を挙げている。実用性と再現性は未検証。

## 依存関係

- READMEの基本手順ではtorch、transformers、sentence-transformersをインストールする。実験24〜26にはcontrib.e_meansを備えたfaissが必要。

## 実行条件

- READMEによるとCPUで実行可能で、多くの実験は16コアで0.5〜3時間かかる。モデルはHugging Face Hubから利用する。一部の実験は中間状態のキャッシュや、ローカルのProject Gutenbergミラーを必要とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `pip install torch transformers sentence-transformers` を実行し、続けて `python experiments/experiment33.py` を実行する。結果の対応関係や取り下げ済みの初期結果はREADMEが案内するRESULTS.mdとCHANGELOG.mdを参照。

## 変更履歴

- 2026-12-30: 初回登録

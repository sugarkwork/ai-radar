---
name: "fable52-fps-repro"
genre: "coding-agent"
url: "https://github.com/wquguru/fable52-fps-repro"
repo: "wquguru/fable52-fps-repro"
license: "MIT"
stars: 129
language: "HTML"
created: "2026-11-11"
updated: "2026-11-11"
forks: 24
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 10509
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された費用・動作検証は投稿者による各1回の実験結果。別環境での再現性や費用は確認されていない。料金表の基準日はREADME記載時点。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/wquguru/status/2120383332722905400"]
fetched_at: "2026-12-01T15:20:12.861404+00:00"
---

# fable52-fps-repro

## 出来ること

- Claude Code 2.1.242以上と利用可能なFable 5.2モデルを使い、プロンプトから音響、材質、3Dモデル、FPSゲームをコード生成する4つの実験を収録。単一HTMLの完成物、プロンプトおよびシステムプロンプト、実行スクリプト、5回分のトークン・キャッシュ・費用集計を参照できる。READMEでは、実験04のFPSについて131 KBの単一HTML、3波のドローン、18個の合成音、投稿者が記載した73ラウンドと折算費用15.96ドルを報告。

## 目的・背景

- AnthropicのFelix RiesebergによるFable 5.2製ブラウザーゲームSaltlineに着想を得て、投稿者自身のプロンプトとスクリプトで4つのコード生成実験を行ったもの。READMEによると、生成物はSaltlineとは別の作品で、Saltlineのコードを含まない。

## 依存関係

- 実行にはClaude Code 2.1.242以上と、アカウントで利用可能なclaude-fable-5-2モデルが必要。ブラウザーでスクリーンショットによる自己点検を行う場合はagent-browserとChromeも必要。実験02の作品説明ではThree.jsを使用すると記載。

## 実行条件

- READMEの手順は、リポジトリをcloneし、`scripts/run.sh 01-audio prompts/01-audio.md 5m 12`を実行してから`python3 scripts/metrics.py`で集計する形式。最後の引数は`--max-budget-usd`に渡す単回実行の予算上限（米ドル）。投稿者は実験費用をAPI価格で換算したもので実際の支払いではないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 前提条件を満たした環境で、`git clone https://github.com/wquguru/fable52-fps-repro && cd fable52-fps-repro`を実行し、続けて` scripts/run.sh 01-audio prompts/01-audio.md 5m 12`、最後に`python3 scripts/metrics.py`を実行する。

## 変更履歴

- 2026-12-04: 初回登録

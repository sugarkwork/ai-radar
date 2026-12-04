---
name: "Research Starter Skills"
genre: "coding-agent"
url: "https://github.com/YCC-Lover/research-starter-skills"
repo: "YCC-Lover/research-starter-skills"
license: "unknown"
stars: 267
language: "Python"
created: "2026-10-05"
updated: "2026-10-31"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 20
size_kb: 27252
archived: false
flags: ["unverified"]
risk_notes: "READMEは中国語で、機能の対応言語は明示されていないため、日本語での利用可否は確認できない。GitHub API上のlicenseもunknownで、READMEはリポジトリ全体に統一ライセンスを追加していないと説明している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120179687917805575"]
fetched_at: "2026-11-30T00:11:17.989892+00:00"
---

# Research Starter Skills

## 出来ること

- 科研の選題・文献検索と読解・論文執筆・审稿対応・実験図表の確認・編集可能な研究発表資料の作成などを支援する、総入口1つと専門モジュール6つのCodex向けスキルを提供する。READMEでは、材料の整理、根拠に沿った文章作成、PPTXや講稿の作成などを挙げている。

## 目的・背景

- 科研訓練や継続的な指導が不足しがちな研究初学者が、手元の文章・ノート・草稿から具体的な研究作業を始められるよう、元となる19篇のチュートリアルをもとに方法を整理・適応・拡張したとREADMEは説明する。

## 依存関係

- スキルのインストールはPython 3.10以上と標準ライブラリで実行可能。通常の文章指導では描画・プレゼンテーション・音声関連の依存は不要。研究発表作成や外部サービスの利用条件は作業経路・環境により異なるとREADMEに記載されている。

## 実行条件

- Codexで利用するスキル。リリースZIPを展開し、catalog.jsonがあるディレクトリで `python scripts/install_skills.py` を実行する。7つのスキルは `$CODEX_HOME/skills`（未設定時は `~/.codex/skills`）にインストールされる。READMEは联网・ファイル変換・外部サービスが環境に依存すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 最新版リリースのAssetsから `research-starter-skills-v<版本>.zip` を取得して展開し、`catalog.json` のあるディレクトリで `python scripts/install_skills.py` を実行する。その後、新しいCodex対話で対象スキルを指定し、草稿・ノートなどの材料と実行したい作業を伝える。

## 変更履歴

- 2026-12-04: 初回登録

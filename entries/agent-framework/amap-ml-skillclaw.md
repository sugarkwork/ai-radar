---
name: "SkillClaw"
genre: "agent-framework"
url: "https://github.com/AMAP-ML/SkillClaw"
repo: "AMAP-ML/SkillClaw"
license: "MIT"
stars: 2825
language: "Python"
created: "2026-04-10"
updated: "2026-10-21"
forks: 292
open_issues: 37
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 2959
archived: false
flags: ["unverified"]
risk_notes: "スキルの自動改善、重複排除、複数エージェント・端末・利用者間での共有効果はREADMEに記載された作者側の説明であり、独立した実用性や再現性は未確認。READMEの提示範囲には、各環境での詳細な導入手順や依存関係の記載がない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Shoumya23/status/2132011866390171784"]
fetched_at: "2026-12-14T20:38:23.191897+00:00"
---

# SkillClaw

## 出来ること

- 公式READMEは、SkillClawをエージェントのセッションデータから再利用スキルを進化させる仕組みと説明している。ローカルAPIプロキシがエージェントのリクエストを仲介し、セッション記録とローカルのスキルライブラリを管理する。複数エージェントや端末、利用者のスキル共有、重複排除、改善、検証もREADMEに挙げられている。これらの効果は作者の説明で、独立検証済みではない。

## 目的・背景

- READMEは、セッションを通じて蓄積した経験を再利用可能なスキルとして整理し、エージェント間で共有することを目的として説明している。

## 依存関係

- 提示されたREADME範囲では、依存パッケージの一覧や追加のサービス要件は確認できない。

## 実行条件

- READMEにはPython 3.10+の表示があり、macOS/Linux向けシェルインストーラーとWindows向け手動Pythonインストール経路を記載。対応エージェントとしてHermes、Codex、Claude Code、OpenClawなどを列挙し、OpenAI互換APIにも言及している。OSごとの詳細条件は提示範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要にある手順は、SkillClawをインストールし、`skillclaw setup`、続けて `skillclaw start --daemon` を実行すること。READMEにはmacOS/Linux用シェルインストーラーとWindows用手動Pythonインストール経路の記載があるが、提示範囲に詳細な導入コマンドはない。この手順の実用性・再現性は未確認。

## 変更履歴

- 2026-12-14: 初回登録

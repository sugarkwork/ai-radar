---
name: "Spotkit"
genre: "coding-agent"
url: "https://github.com/Devesh-Shirsath/spotkit"
flags: ["unverified"]
risk_notes: "添付READMEはKnown limitationsの見出し直後で途切れており、既知の制限の詳細は確認できない。"
repo: "Devesh-Shirsath/spotkit"
stars: 186
forks: 15
open_issues: 3
size_kb: 900
language: "HTML"
created: "2026-09-08"
updated: "2026-10-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RoundtableSpace/status/2125767746881486920"]
fetched_at: "2026-12-30T01:31:32.331638+00:00"
---

# Spotkit

## 出来ること

- 機能の説明をもとに、製品画面を抽象化したSVGイラストを作るためのエージェント用スキル。READMEでは12種類のレイアウト、CSSカスタムプロパティによるテーマ設定、SVGの検査手順を紹介している。

## 目的・背景

- 作者は、画像生成の代わりにモデルがSVGコードを直接書く方式を採用し、編集やテーマ変更が可能で、シリーズ内で統一されたイラストを目指していると説明している。

## 依存関係

- READMEによると追加の依存関係はなく、再生成やcheck.pyの実行にはPython 3を使う。Claude Code、Codexなどのエージェント向けの利用手順がある。

## 実行条件

- Claude CodeまたはCodexでは所定のスキルディレクトリに配置して再起動する。READMEは他のエージェント、Claude.ai、ChatGPTでの利用手順も示している。OS固有の条件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeではリポジトリを ~/.claude/skills/spotkit にクローンして再起動し、機能のイラストを依頼する。Codexでは ~/.agents/skills/spotkit に配置して再起動し、例えば $spotkit an illustration for audit logs と依頼する。生成したSVGは python3 check.py my-feature.svg で検査できる。テーマを連動させる場合、READMEはSVGのインライン配置を案内している。

## 変更履歴

- 2026-12-30: 初回登録

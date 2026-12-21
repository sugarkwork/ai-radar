---
name: "Oh My Hermes (OMH)"
genre: "agent-framework"
url: "https://github.com/witt3rd/oh-my-hermes"
repo: "witt3rd/oh-my-hermes"
license: "MIT"
stars: 412
language: "Python"
created: "2026-04-07"
updated: "2026-09-27"
forks: 38
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 516
archived: false
flags: ["unverified"]
risk_notes: "unverified。READMEに記載された機能・手順の実用性と再現性は未確認。READMEの要件はHermes Agent v0.7.0以上。任意のプラグインにはPython 3.10以上とpyyamlが必要。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GitTrend0x/status/2134861556026343537"]
fetched_at: "2026-12-21T05:46:24.554027+00:00"
---

# Oh My Hermes (OMH)

## 出来ること

- READMEによると、Hermes Agent向けに、複数フェーズのウェブ調査、合意形成型の計画、要件インタビュー、検証付き実行などの組み合わせ可能なスキルを提供する。全体工程の例として `omh-deep-research → omh-deep-interview → omh-ralplan → omh-ralph` が示されている。スキルは依存関係なしで単独利用できるとREADMEは説明している。

## 目的・背景

- oh-my-claudecodeに着想を得て、Hermesのプリミティブ向けにネイティブに再構築したとREADMEに記載されている。

## 依存関係

- スキル単体は依存関係なしとREADMEに記載。任意プラグインはPython 3.10以上とpyyamlが必要。

## 実行条件

- Hermes Agent v0.7.0以上。任意プラグインを使う場合はPython 3.10以上とpyyamlが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順は、`hermes skills tap add witt3rd/oh-my-hermes` を実行し、続けて `hermes skills install omh-deep-research omh-ralplan omh-ralplan-driver omh-deep-interview omh-ralph omh-ralph-driver omh-ralph-task omh-autopilot` を実行する。任意プラグインは `plugins/omh/` を `~/.hermes/plugins/omh/` に配置する方法が記載されている。

## 変更履歴

- 2026-12-21: 初回登録

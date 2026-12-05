---
name: "Super Hermes"
genre: "agent-framework"
url: "https://github.com/Cranot/super-hermes"
repo: "Cranot/super-hermes"
license: "MIT"
stars: 521
language: "PowerShell"
created: "2026-03-06"
updated: "2026-07-27"
forks: 31
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 551
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、品質スコアがAI評価に基づくこと、比較例が2026年3月時点のコードを使ったことが説明されている。分析品質や効果の独立検証は確認できていない。対応言語はREADMEで確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119487363659538818"]
fetched_at: "2026-11-22T14:07:08.319574+00:00"
---

# Super Hermes

> 出典の確認日時: 2026-11-22 14:06 UTC ～ 2026-11-22 14:07 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Super Hermesは問題ごとに分析用の指示（cognitive prism）を生成し、それを実行して分析結果と分析上の制約・見落としを報告する。収録スキルには、単一の分析、複数パスと自己修正、異なる観点からの分析、分析領域の探索、分析の制約報告がある。7種の既成分析レンズも付属する。品質スコアや実例はREADME記載の評価・報告であり、独立に検証された結果ではない。

## 目的・背景

- READMEは、一般的な指摘に加えて、なぜ制約が生じるか、分析で何を見て何を見落としたかを明示することを目的として説明している。

## 依存関係

- 手動導入にはHermes Agentが必要。READMEではHermesが対応する任意のモデルで動作すると説明されている。付属の分析レンズは、Claude CLI、Anthropic API、Cursorなど、システムプロンプトに対応するツールでも利用できると記載されている。

## 実行条件

- Hermes向けのSkills Hub導入、git clone後のスクリプト導入、またはスキルやレンズの手動配置が案内されている。WindowsではPowerShellの導入コマンドが記載されている。Hermesのスキルは新しいセッションで有効になり、現在のセッションで使う場合はREADMEに `/reset` または `--now` が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hermes Skills Hubで `hermes skills install Cranot/super-hermes/skills/prism-scan` を実行する。READMEでは、この方法でprism-scanと7種の既成レンズが導入されると説明している。

## 変更履歴

- 2026-12-05: 初回登録

---
name: "no-slop-design"
genre: "coding-agent"
url: "https://github.com/agshinrajabov/no-slop-design"
flags: ["unverified"]
risk_notes: "成果の品質や改善効果に関する記述はREADME上の作者の説明・自己評価で、独立した実測としては確認していません。"
repo: "agshinrajabov/no-slop-design"
stars: 79
forks: 7
open_issues: 0
size_kb: 14936
language: "Python"
created: "2026-09-03"
updated: "2026-09-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2136337603599200563"]
fetched_at: "2026-12-25T18:47:08.797036+00:00"
---

# no-slop-design

## 出来ること

- コーディングエージェントに、既存デザインシステムの確認、市場・競合調査、デザイン方針とトークンの作成、UI実装、画面の描画・ lint・レビューを行わせるためのスキルを提供します。READMEではClaude Codeのスキルまたはプラグイン、およびAgent Skills形式を読むエージェントでの利用を案内しています。

## 目的・背景

- READMEは、既定のフォントや似通ったレイアウトなど、明確な意図を持たないデザイン判断が画面の画一化につながるという問題意識を説明しています。判断の根拠をブランド属性、コンテンツ、利用者の必要性に結びつけ、調査した参照例や市場の特徴をデザイン方針に反映することを目指すとしています。効果の説明は作者によるもので、独立評価ではありません。

## 依存関係

- READMEによると、スクリプトはPython 3.9以上で、追加依存は不要です。レビュー用の描画にはローカルのChrome、ChromiumまたはEdgeが必要です。

## 実行条件

- README記載の導入先はClaude Code、またはAgent Skillsの`SKILL.md`形式を読むエージェントです。プラグインとして導入する方法と、リポジトリをエージェントのスキル読み込み先へcloneする方法があります。試用には`claude --plugin-dir ./no-slop-design`を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Codeでは`claude plugin marketplace add agshinrajabov/no-slop-design`を実行し、続けて`claude plugin install no-slop-design@no-slop-design`で導入します。別の対応エージェントでは、README記載のリポジトリをスキル読み込み先へcloneします。
2. 作りたい画面や修正内容を通常の言葉で依頼します。
3. READMEの説明では、依頼を受けて市場・言語、既存デザインシステム、記憶に残す要素、表現の強さなどを整理し、調査、方向性、トークン、画面構成、実装、レビューへ進みます。

## 変更履歴

- 2026-12-25: 初回登録

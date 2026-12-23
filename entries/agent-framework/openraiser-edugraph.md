---
name: "EduGraph"
genre: "agent-framework"
url: "https://github.com/OpenRaiser/EduGraph"
repo: "OpenRaiser/EduGraph"
license: "Apache-2.0"
stars: 212
language: "JavaScript"
created: "2026-11-09"
updated: "2026-12-23"
forks: 7
open_issues: 1
commits_30d: 63
commit_cadence: "daily"
commits_90d: 77
size_kb: 46656
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2135678082811908575"]
fetched_at: "2026-12-23T19:47:35.162780+00:00"
---

# EduGraph

## 出来ること

- READMEでは、中国の小中高・大学の課程を対象にした知識グラフ、階層ブラウザー、動的学生シミュレーター、MCP Server、Agent Skills、教学評価器を提供すると説明されています。ブラウザーで使えるオンライン体験も案内されています。

## 目的・背景

- READMEは、中国の課程体系に向けたオープンな教育AI基盤として紹介しています。教科の知識構造や先修関係、教材の章と知識点の対応を参照し、AI助手での授業計画や学習支援に利用する構成を説明しています。

## 依存関係

- READMEは、Agent連携にNode.js 20.11以上が必要で、npm installとAPIキーは不要としています。

## 実行条件

- READMEの説明では、本体はローカル・オフラインで動作し、外部npm依存はありません。オンライン体験はブラウザーから利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動セットアップ手順：
```bash
git clone --depth 1 https://github.com/OpenRaiser/EduGraph.git
npm --prefix EduGraph run setup:agent -- --all
```
Claude CodeまたはCodexなどに、リポジトリをクローンしてREADMEに従ってMCPとSkillsを設定するよう依頼する方法も案内されています。

## 変更履歴

- 2026-12-23: 初回登録

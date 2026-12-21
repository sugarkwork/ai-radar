---
name: "IP as Logo"
genre: "prompt-design"
url: "https://github.com/s1dashu/ip-as-logo-skill"
repo: "s1dashu/ip-as-logo-skill"
stars: 6930
forks: 333
open_issues: 7
size_kb: 29773
language: "unknown"
created: "2026-08-18"
updated: "2026-11-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134622845435088966"]
fetched_at: "2026-12-21T00:01:39.321966+00:00"
---

# IP as Logo

## 出来ること

- AIエージェント向けのマスコット画像生成スキル。基本形状4〜7個、主体2色と背景1色を基本に、丸く単純化したキャラクターを設計する。作者によると、3方向を提案し、承認後に6枚を独立生成する。各画像は自動選別や再試行をせずに返す。

## 目的・背景

- 企業向けの親しみやすいマスコットを制作する際の設計方針をAgent Skills形式でまとめたもの。左下から大きく見える構図、太く丸い形、背景色の指定などを指示する。生成結果は確率的で、個々の制約を満たす保証はない。unverified。実用性・再現性は未確認。

## 依存関係

- Agent Skills互換エージェントと画像生成モデルが必要。READMEはGPT Image 2、Seedance 5.0 Pro、Nano Banana Pro、Nano Banana 2を推奨している。リポジトリには生成用スクリプトや生成依存ライブラリは含まれない。

## 実行条件

- READMEはCodex、Coze、Doubao、YouMind、Manus、Gemini Apps、Replit Agentを対応例として挙げる。対応画像モデルが利用できない場合は画像生成ツールの有効化またはAPIキーの提供が必要とされる。SVGへの自動切り替えは行わない。OS固有の条件はREADMEに記載なし。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills@latest add s1dashu/ip-as-logo-skill` を実行し、対応エージェントを選ぶ。
2. 個人用に共通インストールする場合は末尾に `--global` を付ける。
3. エージェントに `Create a very simple, cute rounded ghost IP character on a solid deep navy background.` と依頼する。
4. 提案された3方向を確認し、生成を承認する。すでに6枚の生成を明示的に許可した場合は承認を省略する設計。

## 変更履歴

- 2026-12-21: 初回登録

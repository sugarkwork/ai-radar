---
name: "Muse 主动学习 Skill"
genre: "agent-framework"
url: "https://github.com/shuo4476-ship-it/muse-active-learning"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。継続的な能力向上の実測結果はREADMEに記載されていない。"
repo: "shuo4476-ship-it/muse-active-learning"
stars: 519
forks: 58
open_issues: 0
size_kb: 638
language: "unknown"
created: "2026-12-06"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134554393915924851"]
fetched_at: "2026-12-21T07:03:53.468751+00:00"
---

# Muse 主动学习 Skill

## 出来ること

- 作者の説明では、Museは行き詰まると記憶を確認し、適切な方法がなければ検索する。推薦理由と制限を示し、利用者の確認後に試す。満足した方法を memory/方法.md に記録し、同じ方法を5回使用し2回改善すると、独立skillへの昇格を提案する。昇格には利用者の承認が必要。

## 目的・背景

- Museが未知の作業に直面した際、既存の方法の参照、必要に応じた検索、利用者の確認、方法の蓄積を行うためのskill。

## 依存関係

- Museのskillsディレクトリと全体設定のAGENTS.mdを利用する構成。追加パッケージや外部検索サービスの具体的な依存関係はREADMEに記載されていない。

## 実行条件

- MuseのskillsディレクトリとグローバルAGENTS.mdを配置・編集できる環境。OS、Museの対応バージョンはREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. skills/muse-active-learning/ をMuseのskillsディレクトリにコピーする。
2. templates/AGENTS-snippet.md の内容をグローバルAGENTS.mdに追加する。
3. memory/方法.md が存在しない場合、templates/方法.md をコピーする（任意）。

## 変更履歴

- 2026-12-22: 初回登録

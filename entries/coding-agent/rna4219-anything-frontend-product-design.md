---
name: "Anything Frontend Product Design"
genre: "coding-agent"
url: "https://github.com/RNA4219/anything-frontend-product-design"
repo: "RNA4219/anything-frontend-product-design"
license: "MIT"
stars: 18
language: "HTML"
created: "2026-11-23"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 9342
archived: false
flags: ["unverified"]
risk_notes: "unverified。README記載の手順や投稿者によるChromeでの測定結果は、独立した環境での動作・再現性を確認していません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/rna4219/status/2130298064380530836"]
fetched_at: "2026-12-09T21:38:16.659797+00:00"
---

# Anything Frontend Product Design

## 出来ること

- 利用者の用事を一つ決め、完了条件を明示して画面を点検するためのスキルです。READMEでは、画面幅や入力方法、操作数、最後に表示された内容を記録する手順を案内しています。製品評価チェックリストや用件別の実サイト観察記録を参照できます。投稿者は、源内AIの非公式リデザイン作例で検索・カテゴリ絞り込み、狭幅表示、キーボード操作などを確認したと説明しています。これはREADMEにある投稿者の報告で、独立した実測ではありません。

## 目的・背景

- 投稿者は、見た目が整っていても利用者が用事を完了しにくいWebサービスがあるという問題意識から、操作フローや情報設計を点検するスキルを作成したと説明しています。READMEは、予約変更など具体的な利用者の用事を出発点に、実画面で測定・評価する方法を示しています。

## 依存関係

- READMEの最短手順では、対象画面とリポジトリ内の `SKILL.md` をエージェントから参照できる状態にします。Art Directionと併用する場合は、両方の `SKILL.md` を参照可能にするよう案内されています。特定のエージェントや実行環境の要件はREADMEで明記されていません。

## 実行条件

- READMEでは、対象の画面をエージェントが参照できる状態で、利用者の用事と確認条件を指定し、実際の画面で評価する手順を示しています。画面幅、入力方法、操作数、最後に表示された内容を結果に記録します。実サイトの観察記録を検索する例として `python scripts/find_journeys.py --task reset --mode mobile --status confirmed --view layout --limit 1` を掲載しています。実行環境の詳細はREADMEで確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリと `SKILL.md`、製品評価チェックリストをエージェントから参照できるようにします。
2. 点検する画面と、利用者が達成する用事を一つ指定します。
3. 何を確認できれば完了かを先に記述します。
4. 実際の画面で操作し、画面幅・入力方法・操作数・最後に表示された内容を記録します。
5. 希望枠が埋まった場合などの失敗経路や、ページを開き直した後の状態も確認します。

## 変更履歴

- 2026-12-09: 初回登録

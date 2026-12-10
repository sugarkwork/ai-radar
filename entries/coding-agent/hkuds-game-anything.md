---
name: "Game-Anything"
genre: "coding-agent"
url: "https://github.com/HKUDS/Game-Anything"
repo: "HKUDS/Game-Anything"
license: "MIT"
stars: 5666
language: "JavaScript"
created: "2026-12-06"
updated: "2026-12-10"
forks: 522
open_issues: 10
commits_30d: 81
commit_cadence: "daily"
commits_90d: 81
size_kb: 311526
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/Shoumya23/status/2130861262167032044"]
fetched_at: "2026-12-10T16:23:13.570057+00:00"
---

# Game-Anything

## 出来ること

- 公式READMEは、学びたい内容をAIで対話型ゲームにし、意思決定や試行を通じて学ぶ開発環境と説明している。ゲーム作成には`ga init`を使い、`ga verify <dir> --only controls`で操作フローを確認できると記載されている。生成されたゲーム、学習効果、各機能の実用性は独立検証していない。

## 目的・背景

- 知識を受動的なクイズではなく、現実的なゲーム内のルールや選択に組み込んで、遊びながら学べるようにすることがREADMEに示された目的。アルゴリズム、音楽理論、法廷証拠などを扱うゲーム例が掲載されている。

## 依存関係

- README上の実行要件はNode.js 20.10以降、Python 3.10以降。個別機能に必要な追加依存は、提示されたREADME範囲からは確認できない。

## 実行条件

- READMEはNode.js 20.10以降とPython 3.10以降を要件として掲げている。Windowsでの`ga init`やテンプレートビルド対応にも言及するが、提示された箇所だけではOS別の全条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには`ga init`でゲームを作成し、`ga verify <dir> --only controls`で操作フローを検証する例が記載されている。`install.sh <workspace>`でコーディングエージェント向けのスキルを導入する手順も掲載されている。詳細な前提やコマンドの全手順は、提示されたREADME抜粋では確認できない。

## 変更履歴

- 2026-12-10: 初回登録

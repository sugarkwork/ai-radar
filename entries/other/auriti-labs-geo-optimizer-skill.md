---
name: "GEO Optimizer"
genre: "other"
url: "https://github.com/Auriti-Labs/geo-optimizer-skill"
repo: "Auriti-Labs/geo-optimizer-skill"
stars: 1543
forks: 187
open_issues: 6
size_kb: 41139
language: "Python"
created: "2026-02-18"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/stretchcloud/status/2136213577170096581"]
fetched_at: "2026-12-25T08:38:04.989536+00:00"
---

# GEO Optimizer

## 出来ること

- Webサイトのクロール可否、構造化データ、コンテンツ、発見性の要素を監査し、0〜100点のスコアと優先修正項目を出力する。geo fix は robots.txt、llms.txt、JSON-LD、メタタグなどの修正案を生成する。通常はプレビューのみで、書き込みには --apply が必要。監査スコアは技術的な準備状況を示し、AI回答での引用を保証しない。修正後スコアもツールによる推定値。

## 目的・背景

- AI検索・回答エンジンがサイトを取得、解析、引用できる状態を点検するためのAEO/GEOツール。READMEはChatGPT、Perplexity、Gemini、Claude、Google AI Overviewsを対象例として挙げる。実際の回答でブランドやドメインが引用されるかを調べる機能は geo citations として区別され、APIキーが必要。

## 依存関係

- READMEはPython 3.10以上を示し、uvxによる実行またはpipによるインストールを案内する。基本監査にはアカウントやAPIキーは不要と記載。geo citations は利用者自身のAPIキーを使用する。その他の依存パッケージやOS別条件は取得済みREADME範囲では確認できない。

## 実行条件

- 監査対象のURLを指定する。CIでは --threshold 70 により70点未満で終了コード1を返す設定が案内されている。実際のAI回答は実行ごとに変動するとREADMEは説明し、geo citations は既定で各クエリを8回サンプルする。過去のベンチマークは自己選択されたサイトの集計で、評価基準v5のスコアとは直接比較できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、uvx --from geo-optimizer-skill geo audit --url https://yoursite.com で監査する。修正案は geo fix --url https://yoursite.com でプレビューできる。書き込みが必要な場合のみ --apply を追加する。継続的な監査には geo audit --url https://yoursite.com --threshold 70 を使用する。

## 変更履歴

- 2026-12-25: 初回登録

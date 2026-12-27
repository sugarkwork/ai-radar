---
name: "asd-ste100-skill"
genre: "coding-agent"
url: "https://github.com/danyuchn/asd-ste100-skill"
repo: "danyuchn/asd-ste100-skill"
license: "MIT"
stars: 7699
language: "Python"
created: "2026-07-20"
updated: "2026-12-20"
forks: 448
open_issues: 2
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 84
size_kb: 172
archived: false
flags: ["unverified"]
risk_notes: "READMEはClaude Code向けと説明しており、投稿文のCodex対応は添付READMEでは確認できない。README自身が、リンターは書き換えとの意味比較や要件強度の保持を検証せず、意味保持を証明しないと明記している。ASD公式の承認語彙約900語は再配布せず、認証済みSTE準拠を保証するものではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131713262043435097"]
fetched_at: "2026-12-27T11:11:04.187999+00:00"
---

# asd-ste100-skill

## 出来ること

- READMEによると、英語文をStrictまたはSTE-flavoredモードで検査し、該当する文を事実・条件・適用範囲を保つ方針で書き換える。違反理由を知りたい場合は差分を求め、前後比較とルール名を出力させる。付属の決定的リンターは、セミコロン、指定リスト内の句動詞、名詞化、宣伝的形容詞、受動態、現在完了形、長文、類義語の交替、対応するリスト項目の接続詞などを検査する。意味保持の検証や、全ての句動詞・名詞句の検査は行わない。

## 目的・背景

- 航空宇宙・防衛分野のSimplified Technical English（STE）の簡潔さ、一文一指示などの考え方を、エージェントが読む英文にも応用するためのスキル。READMEは、曖昧さを減らす考え方を説明する一方、このスキルが公式STE語彙集を収録・検査するものではなく、認証済みSTE準拠も保証しないと明記している。

## 依存関係

- READMEに明示された依存関係は確認できない。

## 実行条件

- READMEはClaude Code向けスキルと説明している。Pythonリンターの実行例として `python scripts/ste-lint.py --baseline 36 SKILL.md` および `python scripts/ste-lint.py examples/linter-edge-cases.md` を掲載している。OSや必要なPythonバージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に従い、スキルをClaude Codeに導入して英文を入力し、Strict（手順・エラー文・ツール説明向け）またはSTE-flavored（README・PR説明・解説文向け）で処理する。ルール違反の理由が必要なら「show the diff」または「which rules did it break」と依頼する。リンターは `python scripts/ste-lint.py <対象ファイル>` で実行でき、README内では `--baseline 36` を付けた例も示されている。

## 変更履歴

- 2026-12-27: 初回登録

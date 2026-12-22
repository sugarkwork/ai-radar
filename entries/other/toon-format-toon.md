---
name: "Token-Oriented Object Notation (TOON)"
genre: "other"
url: "https://github.com/toon-format/toon"
repo: "toon-format/toon"
license: "MIT"
stars: 25743
language: "TypeScript"
created: "2025-10-22"
updated: "2026-12-14"
forks: 1131
open_issues: 3
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 45
size_kb: 3117
archived: false
flags: ["unverified"]
risk_notes: "トークン削減・検索精度に関する数値はREADME掲載のベンチマーク報告であり、独立に再測定していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135028285872714075"]
fetched_at: "2026-12-21T16:34:04.529721+00:00"
---

# Token-Oriented Object Notation (TOON)

## 出来ること

- JSONのオブジェクト、配列、プリミティブを、インデントを使ったネスト表現や、均一なオブジェクト配列の表形式でコンパクトに表現する。JSONとのロスレスな往復変換を意図した形式として説明されている。READMEによると、深いネストや不均一なデータではJSONの方が効率的な場合があり、純粋な表形式データではCSVの方が小さい場合がある。

## 目的・背景

- READMEは、JSONの構造記号がLLM向け入力でトークンを消費する課題に対し、構造を明示しながらトークン数を抑える形式としてTOONを紹介している。README掲載ベンチマークは244件の検索質問・4モデルで評価したとされ、結果はREADME上の報告である。

## 依存関係

- READMEに記載された依存関係の情報は確認できない。

## 実行条件

- READMEにはNode.js系のCLI例として `cat data.json | npx @toon-format/cli --stats` が掲載されている。各言語ポートの実行条件はこのREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JSONを標準入力から渡して、TOON出力とトークン見積もりを表示する例: `cat data.json | npx @toon-format/cli --stats`。READMEではインストール不要の試用例として紹介されている。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "nihaisha"
genre: "rag"
url: "https://github.com/JuneYaooo/nihaisha-nishi-tcm"
repo: "JuneYaooo/nihaisha-nishi-tcm"
license: "unknown"
flags: ["low-quality", "unverified"]
risk_notes: "著者の評価で能力境界の通過率が5/60、重大な安全上の問題が1/720と報告されている。独立検証結果ではない。 ライセンスは取得済み情報では不明。教材の再利用条件も未確認。READMEではRAG＋知識グラフモードは下架中で利用不可。著者の評価では能力境界の通過率が8.3%（5/60）、重大な安全上の問題の記録が1/720であり、医療判断には使用しない。 GitHub APIでライセンスを確認できていません。"
stars: 2343
forks: 518
open_issues: 3
size_kb: 96848
language: "Python"
created: "2026-05-27"
updated: "2026-12-16"
archived: false
commits_30d: 2
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2133907632683446385"]
fetched_at: "2026-12-23T10:57:41.957573+00:00"
---

# nihaisha

## 出来ること

- Claude Code、Codex、OpenClaw向けのSkill。READMEによると、症状、方剤、穴位、課次などで講座資料を検索し、方証比較、復習計画、スクリーンショットやPDFの出典索引を参照できる。個人の診断や処方、用量指導は対象外。

## 目的・背景

- 倪海厦の中医講座を検索可能な資料に整理し、講座本文と補足資料の出典を区別して学習するためのプロジェクト。

## 依存関係

- 通常モードはリポジトリ内の references/、assets/ と軽量検索スクリプトを使用する。READMEでは追加依存関係は不要と説明されている。

## 実行条件

- Claude Code、Codex、OpenClawのSkillとして利用する。OSやランタイムのバージョン要件は添付READMEの取得範囲では不明。RAG＋知識グラフモードは現在利用不可と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリの SKILL.md を入口として対応エージェントにSkillを導入する。導入後、例えば「这句话出自哪一课、哪一页？」と質問し、講座とページの出典を確認する。具体的なインストールコマンドは添付READMEの取得範囲では確認できない。

## 変更履歴

- 2026-12-23: 初回登録

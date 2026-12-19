---
name: "Rattle"
genre: "other"
url: "https://github.com/anthropics/rattle"
repo: "anthropics/rattle"
license: "Apache-2.0"
stars: 10215
language: "Rust"
created: "2026-12-17"
updated: "2026-12-17"
forks: 535
open_issues: 65
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 151161
archived: false
flags: ["unverified"]
risk_notes: "Research previewで、保守されておらず、セキュリティ監査も未実施。READMEは本番用途や信頼できないコードの検証に使わないよう明記している。実用上の性能・効果は独立検証していない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Layton_Gott/status/2133982297867124923"]
fetched_at: "2026-12-19T03:19:37.746811+00:00"
---

# Rattle

## 出来ること

- Rust風の依存型付き言語で、関数のrequires/ensures契約をAnTTで記述し、MIR上の証明義務を扱う。READMEによると、検証済みバックエンドでx86 Linux実行ファイルへ変換する。README掲載のデモには、式言語コンパイラ、zlib、レイトレーサー、およびx86モデル上でのLinuxやアプリケーションの実行がある。

## 目的・背景

- 高性能な汎用プログラムを、比較的小さな信頼基盤と強い正当性保証のもとで開発することを目指す研究プレビュー。READMEは、LLMがコードを書く状況で形式検証が重要になるという設計意図を説明している。

## 依存関係

- ツールチェーンのブートストラップはAnTTとRustツールチェーンに依存する。リポジトリはBazelを使うmonorepo風の構成を前提としている。

## 実行条件

- READMEが現在サポート対象として挙げるのはx86-64 Linuxで、glibcなし。x86/Linuxの実機との一致は証明ではなくテスト対象とされ、実行時に環境仮定を検査しないと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rattleプログラムを書く場合は、READMEが案内する手順に従ってコンパイラをソースからビルドし、ガイドを読む。AnTTの学習にはprimer、AIモデルと作業する場合はリポジトリ内の2つのAgent Skillsを参照する。

## 変更履歴

- 2026-12-19: 初回登録

---
name: "AI Marketing Suite for Claude Code"
genre: "coding-agent"
url: "https://github.com/zubair-trabzada/ai-marketing-claude"
repo: "zubair-trabzada/ai-marketing-claude"
license: "MIT"
stars: 3065
language: "Python"
created: "2026-03-02"
updated: "2026-03-02"
forks: 753
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 132
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は分析軸が5つとする一方、READMEの採点方法は6カテゴリを列挙している。READMEの使用例も6カテゴリの結果を表示しながら5つの並列エージェントと説明しており、軸数とエージェント数は一致しない。 投稿文は分析軸を5つと説明しているが、READMEの採点方法には6カテゴリが記載されている。READMEの使用例には6カテゴリの結果と「5 parallel agents」の両方があり、実際の分析構成は資料内でも一致しない。機能や効果の実機確認はしていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2136025337494749601"]
fetched_at: "2026-12-24T14:43:51.603391+00:00"
---

# AI Marketing Suite for Claude Code

## 出来ること

- READMEでは、Claude Codeからサイトのマーケティング監査、コピー生成、メールシーケンス、SNS投稿カレンダー、広告案、ファネル・競合・ランディングページ・SEO・ブランド分析、提案書やレポートの作成などを行うスキル群として説明されている。`/market audit <url>` は5つの並列エージェントを起動すると記載。PDFレポート生成にはReportLabが任意で必要。

## 目的・背景

- 起業家、代理店運営者、個人事業者向けに、マーケティング分析や成果物作成をClaude Code上で支援することをREADMEは目的としている。READMEに記載された機能説明と利用例に基づく情報であり、分析精度や時間短縮の効果を独立に確認したものではない。

## 依存関係

- READMEはClaude Codeを利用環境として案内している。PDFレポート機能の追加要件として `pip install reportlab` を記載。その他のPython依存関係の詳細は、提供されたREADME本文からは確認できない。

## 実行条件

- READMEの手順は、シェルで `curl` を使うワンコマンド導入、または `git clone` 後に `./install.sh` を実行する手動導入。対象OSや必要なClaude Codeの版はREADME本文に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動手順は、リポジトリをcloneし、ディレクトリに移動して `./install.sh` を実行する。PDFレポートを使う場合は任意で `pip install reportlab` を行う。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "jev-lint"
genre: "coding-agent"
url: "https://github.com/ckorhonen/jev-lint"
license: "MIT"
flags: ["unverified"]
risk_notes: "README記載の違反数、精度、速度、費用などは作者側の実験・説明に基づく。独立した再現確認はしていない。"
repo: "ckorhonen/jev-lint"
stars: 21
forks: 4
open_issues: 4
size_kb: 13979
language: "HTML"
created: "2026-09-26"
updated: "2026-12-10"
archived: false
commits_30d: 62
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132468391872958507"]
fetched_at: "2026-12-26T17:02:42.661572+00:00"
---

# jev-lint

## 出来ること

- Claude CodeまたはCodexがファイルを編集した後に、設定したチーム規則への違反を判定してエージェントへ伝える。READMEではTypeScript/React、Swift/SwiftUI、Kotlin、Rust、Python、Ruby、Bazelなどのルールパックや、独自ルールの追加・範囲設定を案内している。

## 目的・背景

- 正規表現などで決定的に検査しにくいチーム固有の規則を、コードレビューまで待たずファイル編集直後に確認することを目的としている。READMEは違反削減やレビュー負荷の低減を効果として説明しているが、数値は作者側の実験結果であり独立検証済みではない。

## 依存関係

- 導入にはbunxまたはnpxを利用できる。READMEはTypeSafe Jevを既定の判定先として挙げ、Cloudflare ClefとOpenAI Decisionsを任意の代替として案内している。

## 実行条件

- READMEに記載された対応エージェントはClaude CodeとCodex。導入後のフックが編集直後に判定を行う。README抜粋にはOSや必要ランタイムの網羅的な条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリで `bunx @ckorhonen/jev-lint setup` または `npx @ckorhonen/jev-lint setup` を実行する。READMEの案内では判定先や既存認証情報を確認し、ローカルのドライランを確認してから `--apply` でフックを導入する。`--claude-only`、`--codex-only`、`--project`、`--pre`、`--async`、`--skills` などのオプションも記載されている。

## 変更履歴

- 2026-12-26: 初回登録

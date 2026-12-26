---
name: "design-anti-slop"
genre: "coding-agent"
url: "https://github.com/prathameshagrawal/design-anti-slop"
repo: "prathameshagrawal/design-anti-slop"
license: "unknown"
stars: 107
language: "unknown"
created: "2026-05-10"
updated: "2026-05-10"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 46
archived: false
flags: ["unverified"]
risk_notes: "READMEはMITと記載しているが、取得済みリポジトリAPI情報のlicense値はunknown。ライセンス表記の差を解消できていないため、利用前にリポジトリのLICENSEを確認してください。機能説明はREADME記載に基づき、独立した実動作確認はしていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:09:34.869809+00:00"
---

# design-anti-slop

## 出来ること

- READMEによると、AI生成のランディングページやダッシュボードにありがちな視覚・構造・概念上のパターンを扱うClaude skill。生成前はコードを書く前に4つの質問を行い、既存デザインのレビュー時は視覚・構造・概念の3層で監査して修正案を優先順位付けする。READMEに記載された機能説明であり、独立した実動作確認は未実施。

## 目的・背景

- READMEは、特定の色やトークンを禁止するだけでは設計の偏りを解消できず、生成前に具体的な方向性を定めることを狙いとして説明している。

## 依存関係

- READMEの導入例はnpx skills addを使用する。個別の依存パッケージやバージョン指定はREADMEに記載なし。

## 実行条件

- READMEはClaude Code、Cursor、Gemini CLI、Codexなど10以上のエージェントで動作すると記載している。対応する全エージェント、各環境の要件、バージョン条件はREADMEに列挙されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド: `npx skills add https://github.com/prathameshagrawal/design-anti-slop --skill design-anti-slop`。

## 変更履歴

- 2026-12-26: 初回登録

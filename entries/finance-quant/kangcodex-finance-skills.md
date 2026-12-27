---
name: "finance-skills"
genre: "finance-quant"
url: "https://github.com/kangcodex/finance-skills"
repo: "kangcodex/finance-skills"
license: "MIT"
stars: 0
language: "Python"
created: "2026-06-25"
updated: "2026-12-15"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 422
archived: false
flags: ["unverified"]
risk_notes: "README記載の評価結果はリポジトリ作者による報告で、独立検証ではない。投資成績や予測精度を示すものではなく、バックテスト期間・手数料・検証条件もREADMEでは確認できない。smart-money-tracker配下はAGPL-3.0で、リポジトリ全体のMITライセンスと異なる。金融助言スキルの利用条件や実際の適用範囲はREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:35:41.924773+00:00"
---

# finance-skills

## 出来ること

- READMEでは、smart-money-tracker（SEC 13F・STOCK Act・House Clerk情報の照合）、daily-market-watch（市場ニュース・地域別分析）、thematic-stock-picker（テーマ別銘柄スクリーニング）、sg-financial-advisor（シンガポールの保険・CPF関連分析）、news-rss-watch（RSS/Atom監視）の5スキルを紹介している。各スキルは個別に導入できる。

## 目的・背景

- 金融市場の質問に対し、各スキルのワークフロー、参照資料、例、必要に応じて決定的なスクリプトを使い、出典付きレポートまたはフィード出力を作ることを目的としている。READMEは、エージェントが根拠のない回答をしないための構成だと説明している。

## 依存関係

- 導入例は `npx skills add kangcodex/finance-skills`。READMEはskills CLIでCodex、Claude Code、OpenCode、Cursorなどに導入できるとしている。開発時の例として `uv sync --project skills/smart-money-tracker` を記載。各スキルの実行時依存関係やAPIキー要件はREADMEからは特定できない。

## 実行条件

- README記載の導入経路はskills CLIまたは手動コピー。CLIではシンボリックリンクまたはコピーを選べる。対応エージェントとしてCodex、Claude Code、OpenCode、Cursorなどを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`npx skills add kangcodex/finance-skills` で導入する。特定スキルのみ導入する場合は `npx skills add kangcodex/finance-skills --skill thematic-stock-picker` のように指定する。READMEの手順をここで実行したわけではない。

## 変更履歴

- 2026-12-27: 初回登録

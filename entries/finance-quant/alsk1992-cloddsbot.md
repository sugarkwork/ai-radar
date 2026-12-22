---
name: "CloddsBot"
genre: "finance-quant"
url: "https://github.com/alsk1992/CloddsBot"
repo: "alsk1992/CloddsBot"
license: "MIT"
stars: 3194
language: "TypeScript"
created: "2026-01-26"
updated: "2026-12-11"
forks: 406
open_issues: 59
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12149
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135080360077881846"]
fetched_at: "2026-12-22T00:19:26.478087+00:00"
---

# CloddsBot

## 出来ること

- 作者は、Cloddsを予測市場、暗号資産現物、レバレッジ付き先物などを扱う個人向けAI取引端末と説明している。READMEにはPolymarket、Kalshiを含む10の予測市場プラットフォーム、118以上の取引戦略、リスク管理機能などが記載されている。これらの機能や効果はREADME上の説明であり、独立した実績確認ではない。

## 目的・背景

- READMEによると、Solana上のColosseum Agent Hackathon向けに12日間で開発された自律取引エージェント。

## 依存関係

- README記載の導入条件はNode.js 22以上。Node.js 20は非対応で、依存関係のインストールに失敗する可能性があるとREADMEに記載されている。

## 実行条件

- README記載ではAnthropic APIキーを設定して起動する。リリース版の導入にはnpmが必要。

対応言語: READMEはUIの言語セレクターに9言語、製品のi18n欄にEN、ZH、ES、JA、KO、DE、FR、PT、RU、ARの10言語を記載している。これらはUI翻訳の説明であり、AI入出力の対応言語範囲はREADMEから確認できない。（出典: https://github.com/alsk1992/CloddsBot）
日本語対応: UIのi18n対象として日本語（JA）が列挙されている。AIの入力・出力での日本語対応はREADMEから確認できない。（出典: https://github.com/alsk1992/CloddsBot）

## 最短手順

- README記載の手順: `npm install -g https://github.com/alsk1992/CloddsBot/releases/latest/download/clodds.tgz --loglevel=error` を実行し、続けて `clodds onboard` を実行する。セットアップウィザードでAPIキーやメッセージングチャネルを設定する。ソースからの場合は、公式リポジトリをcloneし、`npm install`、`.env.example`の複製、`ANTHROPIC_API_KEY`の設定、`npm run build`、`npm start`を行う。実用性や再現性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録

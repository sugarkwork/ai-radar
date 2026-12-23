---
name: "Chan Structure Workstation"
genre: "finance-quant"
url: "https://github.com/JustinGongjj/chan-structure-workstation"
flags: ["unverified"]
risk_notes: "READMEは線段を3筆の近似で処理し、背馳を数値閾値で判定すると明記。収益性や実運用上の優位性は確認できない。Node.jsの最低要件は本文の18以上とバッジの20以上で食い違う。ライセンスはMITと記載されているが、LICENSE本文は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "JustinGongjj/chan-structure-workstation"
stars: 572
forks: 11
open_issues: 1
size_kb: 3587
language: "JavaScript"
created: "2026-10-27"
updated: "2026-11-19"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 93
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2135540441990992359"]
fetched_at: "2026-12-23T22:02:06.615501+00:00"
---

# Chan Structure Workstation

## 出来ること

- OHLC系列から分型・筆・線段・中枢・背馳・1〜3類の売買点を解析する。MACD面積とDIF極値を比較し、複数時間足の信号を表示する。バックテストでは勝率、平均将来リターン、利益因子、ランダム保有との超過リターンを集計する。理論項目をチャート上で段階的に表示できる。

## 目的・背景

- 作者は缠論の価格構造を決定論的なJavaScriptエンジンで可視化し、学習と検証に利用することを目的としている。線段処理には近似があり、背馳判定も数値条件に依存する。

## 依存関係

- READMEによればエンジンはJavaScript製で、実行時の外部依存パッケージはゼロ。市場データは外部サービスから取得し、作者はAPIキー不要としている。

## 実行条件

- Node.jsを使用する。最低バージョンはREADME本文で18以上、バッジで20以上とされる。OS要件と端末別の動作条件は不明。市場データ取得には外部サービスへの接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのコード例では、リポジトリ内で `const { analyze } = require('./server/lib/chan');` により解析関数を読み込み、OHLC系列 `bars` を `analyze(bars, { period: 'day' })` に渡す。戻り値の `trend`、`pivots`、`beichi`、`signals`、`summary` を参照する。barsの厳密な入力形式と画面の起動コマンドは添付READMEでは確認できない。

## 変更履歴

- 2026-12-23: 初回登録

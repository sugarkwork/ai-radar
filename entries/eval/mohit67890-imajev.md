---
name: "imajev"
genre: "eval"
url: "https://github.com/mohit67890/imajev"
repo: "mohit67890/imajev"
license: "Apache-2.0"
stars: 449
language: "Python"
created: "2026-09-23"
updated: "2026-10-10"
forks: 50
open_issues: 50
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 20230
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク順位・スコアはREADMEに記載された作者の報告で、独立した再測定はしていない。README本文は提示範囲の途中で切れているため、依存関係、実行条件、ライセンス詳細はREADME記載範囲から確認できない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137541824734503287"]
fetched_at: "2026-12-29T01:48:12.501903+00:00"
---

# imajev

## 出来ること

- READMEでは、2B・4B・9Bのモデルが、画像・記録・文章を入力として、利用者が定義した選択肢ごとの確率と「判断できない」回答を返すと説明されている。質問形式はREADMEにある例ではchoiceとnoul。READMEの作者は、確信がある場合にシステムが処理し、それ以外を人に回す用途を掲げている。

## 目的・背景

- 作者は、返品、返金、問い合わせ振り分け、書類や写真の確認など、業務上の判断を支援する用途を挙げている。READMEにはJevBench、Image JevBench、DecisionBenchの順位とスコアが掲載されているが、いずれもREADME上の作者による報告であり、ここでは独立検証済みの性能として扱わない。

## 依存関係

- READMEの提示範囲では、モデル実行に必要な依存関係を確認できない。

## 実行条件

- READMEにはMac Studioでの作者による実行例があるが、これは作者の報告であり、対応OSや必要なハードウェア条件の網羅的な記載は提示範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例では、Pythonからrequestsを使い、stateとquestionsを含むJSON、および画像ファイルをHTTP POSTで送信する。例ではchoice形式で選択肢をcriteriaに列挙し、noul形式では命題文をinstructionsに指定する。返却例には選択肢ごとのprobabilities、confidence、unknown_probability、abstainedが含まれる。掲載コードの送信先URLは提示資料で非公開化されているため、そのままでは接続先を特定できない。

## 変更履歴

- 2026-12-29: 初回登録

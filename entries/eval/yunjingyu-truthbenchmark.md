---
name: "TruthBenchmark"
genre: "eval"
url: "https://github.com/yunjingyu/TruthBenchmark"
repo: "yunjingyu/TruthBenchmark"
license: "MIT"
language: "TypeScript"
created: "2026-12-20"
updated: "2026-12-22"
commit_cadence: "daily"
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べるv1.4.12への更新時期は、確認したREADME本文では確認できません。READMEはアプリ表示言語としてEnglish / 한국어を掲げていますが、モデルへの日本語入力・出力対応は確認できません。"
stars: 37
forks: 2
open_issues: 0
size_kb: 12767
commits_30d: 23
commits_90d: 23
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135199526764130417"]
fetched_at: "2026-12-22T03:48:41.419322+00:00"
---

# TruthBenchmark

## 出来ること

- 公式READMEによると、同じ問題に対するモデルの回答、採点根拠、正答率、トークン使用量を比較できます。Truth 200はAIME数学、LiveCodeBenchプログラミング、GPQA Diamond科学、IFEval指示追従の各50問で構成されると説明されています。初回応答までの時間やprefill・decode速度は、取得できる場合に表示されます。選択した問題を英語または韓国語の1080p MP4動画に書き出す機能も記載されています。これらはREADMEが説明する機能です。

## 目的・背景

- 同じ問題を使い、モデルの回答、正答率、トークン使用量などを比較するためのベンチマークアプリです。READMEは、モデルや量子化版の比較と、結果の根拠を確認する用途を案内しています。

## 依存関係

- OpenAI互換APIサーバーへの接続が必要です。READMEは、質問セットと採点ツールを初回に取得・検証すると説明しています。その他の依存関係はREADME本文から確認できません。

## 実行条件

- README記載の配布対象はWindows x64とLinux x64です。WindowsではセットアップEXEまたはポータブルZIPを使う手順が掲載されています。Linuxの導入手順はREADMEからリンクされた別資料にありますが、ここではその内容を確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Windows x64では公式リリースからセットアップEXEを取得して実行するか、ポータブルZIPを展開して`truth-benchmark.exe`を開きます。
2. アプリでTruth 200の準備を選び、問題セットと採点ツールを取得・検証します。必要ならカスタム問題パックをインポートします。
3. プロジェクトを作成し、Quick、Standard、Customの採点モードを選びます。
4. Connect & runでOpenAI互換サーバーのベースURLとモデルIDを入力し、サーバーに合わせてreasoning levelと並列数を設定して実行します。
5. 問題グリッドから回答と採点根拠を確認します。READMEは、GPQAの例題をオフラインに保つよう案内しています。

## 変更履歴

- 2026-12-22: 初回登録

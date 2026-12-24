---
name: "No-Repaint Honesty Kit"
genre: "finance-quant"
url: "https://github.com/HuntersAlgo/no-repaint-honesty-kit"
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者の説明で、独立した動作確認は未実施です。Pythonリプレイで使うNQ 1分足データの入手先や形式以外の実行依存関係はREADMEに記載がありません。作者は、第三者のクローズドソース指標すべてを自動検出するものではないと説明しています。"
repo: "HuntersAlgo/no-repaint-honesty-kit"
stars: 2
forks: 2
open_issues: 0
size_kb: 34
language: "C#"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "MPL-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_zheergen/status/2136115847685132503"]
fetched_at: "2026-12-24T19:28:20.045186+00:00"
---

# No-Repaint Honesty Kit

## 出来ること

- READMEによると、TradingViewのチャート上で、形成中のバーで現れて確定時に消える信号、`request.security()`のlookaheadに関係する信号、過去のピボット位置に遡って描かれる信号を、再描画する例と確定版で並べて表示します。形成中に現れてバー確定までに消えた信号を記録する機能も説明されています。別のストラテジー用スクリプトは、同じルールを同じバーとコストで再描画版・確定版として計上し、結果を並べる構成です。これらはREADMEに記載された機能であり、独立検証済みの結果ではありません。

## 目的・背景

- READMEは、本ツールをTradingView上で再描画の例と確定版を比較するための無料・オープンソースのインジケーターと説明しています。また、作者のTradingViewプロフィールで信頼構築の目的で公開され、HuntersAlgoのストラテジーのロジックは含まないと記載しています。第三者のクローズドソース指標をすべて自動検出する用途ではありません。

## 依存関係

- READMEに明示された範囲では、インジケーターとストラテジーはTradingViewのPine Editorに貼り付けて使うPine Script v6です。Pythonリプレイは `tools/nr_backtest_replica.py` とNQ 1分足データのParquetファイルを使う手順が示されています。Pythonパッケージなど、その他の依存関係はREADMEに記載されていません。

## 実行条件

- README記載のPythonリプレイ実行例は `python tools/nr_backtest_replica.py path/to/NQ_1min_bars.parquet` です。入力データはNQ 1分足のParquetファイルとされています。TradingViewスクリプトはTradingViewのPine Editorに貼り付ける手順ですが、必要なアカウント条件や対応環境の詳細はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に従い、`src/no_repaint_honesty_kit.pine` をTradingViewのPine Editorに貼り付けます。ストラテジー比較には `src/no_repaint_backtest_check.pine` を使います。Pythonでの履歴リプレイは、NQ 1分足のParquetファイルを用意し、`python tools/nr_backtest_replica.py path/to/NQ_1min_bars.parquet` を実行します。

## 変更履歴

- 2026-12-24: 初回登録

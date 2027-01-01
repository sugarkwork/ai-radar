---
name: "FrameStall"
genre: "eval"
url: "https://github.com/itsdways/framestall"
repo: "itsdways/framestall"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 20
archived: false
flags: ["unverified"]
risk_notes: "計測対象はアニメーションコールバック間の時間であり、GPU実行時間や遅延原因を直接測定しない。first-use計測も、指定した処理完了までを対象とし、描画完了や原因を保証しない。README記載の手順・機能について、実機での独立検証は未実施。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:53:29.291834+00:00"
---

# FrameStall

## 出来ること

- ブラウザーのアニメーションコールバック間隔を記録し、サンプルをCSVで出力できる。複数回の計測を比較し、p95、p99、100 ms以上の停止率などをレポートできる。first-use用の計測では、指定した処理の完了までの時間を記録し、成功した反復、失敗、重複・不足で判定不能な計測をレポートする。READMEは依存関係なし、ローカル実行、テレメトリー送信なしと説明している。

## 目的・背景

- 平均FPSだけでは見つけにくいフレーム間隔のスパイクを記録し、同一条件での変更前後を比較する小規模なワークフローを提供する。READMEは、ゲーム内の操作経路で記録し、同じブラウザー、端末、解像度、シーン、入力経路を揃えるよう案内している。

## 依存関係

- READMEはフレーム記録ツールをdependency-freeと説明している。テストにはNode.js 20以降が必要。

## 実行条件

- デモはリポジトリのディレクトリで `python3 -m http.server 8000` を起動してブラウザーで開く。ゲームへの組み込みでは `frame-stall.mjs` をコピーし、ゲームページ内で記録する。Node.js 20以降で `node --test` を実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのディレクトリで `python3 -m http.server 8000` を実行し、ブラウザーでデモを開いて記録する。2. **Simulate a 140 ms stall** をクリックし、停止後にCSVを出力して間隔を確認する。ゲームを計測するときは、同じページ内で `recordFrames()` を呼び、対象操作の後に `stop()` して `summarize(samplesMs, 1000 / 60)` を使う。変更前後の比較では同じブラウザー、端末、内部解像度、シーン、入力経路を揃え、複数回の計測を比較する。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "NoPeWorld"
genre: "eval"
url: "https://github.com/yuhangdai427/NoPeWorld"
repo: "yuhangdai427/NoPeWorld"
license: "Apache-2.0"
stars: 216
language: "Python"
created: "2026-11-20"
updated: "2026-11-23"
forks: 2
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 4049
archived: false
flags: ["unverified"]
risk_notes: "74%から16%はREADMEが報告するTask 2の集計値です。独立した再測定はしていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2124989619150200942"]
fetched_at: "2026-12-27T18:10:58.664904+00:00"
---

# NoPeWorld

## 出来ること

- 凍結した動画ワールドモデルの内部状態を小規模なheadで読み取り、障害物に衝突する動きを安全な動きに置き換える仕組みです。collision modeは現在チャンクの最初のdenoising stepを参照し、prediction modeは前チャンクを参照します。

## 目的・背景

- READMEでは、6種類のワールドモデルを対象としたNoPeBench Task 2で、障害物を通過または消失させる動画の割合が、collision modeにより平均74%から16%になったと報告しています。これはREADME記載の評価結果です。

## 依存関係

- world model本体は同梱されず、各モデルの公式コードと重みをそれぞれのPython環境へ導入したうえで本パッケージを導入します。Task 2 evaluatorにはOpenCVを追加できます。

## 実行条件

- Linux、Python 3.10以上、VRAM 80 GB以上が必要とREADMEに記載されています。96 GBを推奨し、WorldPlay2の実行やEcho-WMの学習には96 GB GPUが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install -e .`でパッケージを導入し、`nopebench-download --what weights`と`nopebench-download --what data --tasks task2`で重みとTask 2データを取得します。その後、`nopeworld-infer`でrawまたは`nopeworld_collision`を実行し、評価にはevaluator環境で`nopebench-eval`を使います。

## 変更履歴

- 2026-12-27: 初回登録

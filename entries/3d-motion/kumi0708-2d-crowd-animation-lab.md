---
name: "2D 群衆アニメーション ラボ"
genre: "3d-motion"
url: "https://github.com/kumi0708/2d-crowd-animation-lab"
repo: "kumi0708/2d-crowd-animation-lab"
license: "MIT"
stars: 0
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 31097
archived: false
flags: ["unverified"]
risk_notes: "GitHub READMEの記述とリポジトリ内テスト結果に基づく登録。第三者による実用性・再現性の確認は未実施。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138923196791374084"]
fetched_at: "2027-01-01T13:09:20.222017+00:00"
---

# 2D 群衆アニメーション ラボ

## 出来ること

- ブラウザ上で群衆スプライトの同期状態を比較する。全員同じ開始位置、ランダム開始位相、再生速度のばらつき、x座標に基づくウェーブを切り替え、同期度 R とグラフをリアルタイム表示する。クリックまたはタップで近くの個体、Spaceで全員を驚かせる操作もある。画像ファイルを使わず、鶏・観客・クラゲ等の絵をコードで生成する。

## 目的・背景

- 同じループを同時に先頭から再生すると群衆の動きが揃い続ける問題を扱う。開始位置のランダム化で初期同期を崩し、速度差で位相を変化させ、共有時計と位置から位相を決めるウェーブで空間的な動きを表現する。READMEは速度差だけでは開始直後の同期を解消しないこと、歩行では移動速度にも同じ倍率を掛けないと足滑りが生じることなどの注意点を説明している。

## 依存関係

- READMEによると、実行時の依存ライブラリはなく、ビルドも不要。ES Modulesを使うため、ローカルでは静的ファイルを直接開かずサーバー経由で実行する。

## 実行条件

- ブラウザでGitHub Pagesのデモを利用できる。ローカル実行にはNode.jsが必要で、READMEは `node tools/serve.mjs` を案内している。キャプチャツールにはGoogle Chromeが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザで https://kumi0708.github.io/2d-crowd-animation-lab/ を開き、`1`〜`4`で比較・全員同じ・ランダム・ウェーブを切り替える。ローカルではリポジトリを取得し、`node tools/serve.mjs` を実行して表示されたローカルURLをブラウザで開く。

## 変更履歴

- 2027-01-01: 初回登録

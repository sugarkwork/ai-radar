---
name: "Xpedite"
genre: "finance-quant"
url: "https://github.com/morganstanley/Xpedite"
repo: "morganstanley/Xpedite"
license: "Apache-2.0"
stars: 222
language: "Python"
created: "2018-06-29"
updated: "2026-12-15"
forks: 53
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 525209
archived: false
flags: ["unverified"]
risk_notes: "READMEは作者側の説明と手順の出典です。記載された性能分析機能や計測結果は独立検証されていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:46:27.637807+00:00"
---

# Xpedite

## 出来ること

- C++プログラムにプローブを埋め込み、実行中プロセスの指定区間について時間やハードウェア性能カウンターを収集するプロファイラです。READMEは、複数ビルドのプロファイル比較による回帰検出や、Jupyterシェルでの性能データの分析・可視化も機能として説明しています。

## 目的・背景

- 低遅延システムでは、サンプリング型プロファイラの計測が待機ループに偏り、イベント処理の重要区間を捉えにくい場合があるとして、対象区間をプローブで囲む方式を採用したとREADMEは説明しています。

## 依存関係

- README記載のビルド要件は、Linux、Intelハードウェア、CMake 3.4以降、GNU gcc 5.2以降、Python 3、pybind11、Python 3 venvです。

## 実行条件

- READMEではLinux kernel 2.5以降のIntel環境を要件として挙げています。ビルド後、計測対象のC++プログラムへプローブを挿入し、フレームワークを初期化してAppInfoファイルを作成します。プロファイラはそのファイルを使って稼働プロセスへ接続します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリのソースディレクトリで `./build.sh` と `./install.sh` を実行し、`xpedite` のシェルエイリアスを設定する流れです。計測対象のC++コードには `XPEDITE_TXN_SCOPE` や `XPEDITE_PROBE` を追加し、`xpedite::framework::initialize(...)` でAppInfoファイルのパスを指定します。その後、READMEの例に従ってC++プログラムをビルドし、`profileInfo.py` を用意してプロセスを計測します。

## 変更履歴

- 2026-12-27: 初回登録

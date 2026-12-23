---
name: "Prophet"
genre: "finance-quant"
url: "https://github.com/meta/prophet"
repo: "meta/prophet"
license: "MIT"
stars: 20568
language: "Python"
created: "2016-11-16"
updated: "2026-12-07"
forks: 4665
open_issues: 473
commits_30d: 22
commit_cadence: "daily"
commits_90d: 34
size_kb: 68560
archived: false
flags: ["unverified"]
risk_notes: "元投稿はAIを使った市場予測システムの設計案としてProphetを挙げていますが、投稿にある効果は独立に検証されていません。Prophetの公式READMEも金融市場向けの性能や収益性を示していません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:44:14.066775+00:00"
---

# Prophet

## 出来ること

- 加法モデルに基づく時系列予測手法です。非線形トレンドに年・週・日の季節性と休日効果を加えて予測します。公式READMEは、季節性が強く複数年分の履歴がある時系列に適すると説明しています。市場予測への有効性や収益性は示していません。

## 目的・背景

- FacebookのCore Data Scienceチームが公開したオープンソースソフトウェアです。READMEでは、欠損データやトレンドの変化に頑健で、外れ値も通常うまく扱うと説明しています。これは公式READMEの説明であり、金融データでの独立した実績確認ではありません。

## 依存関係

- Python版はpipで導入でき、モデル実行ファイルのコンパイルに固定版cmdstanを使い、必要に応じてダウンロード・導入するとREADMEにあります。既存のcmdstanを使う設定も記載されています。

## 実行条件

- README記載のPython版はPython 3.7以上が最低要件です。LinuxではコンパイラとPython開発ツールが必要で、VMの場合は導入時4GB以上、利用時2GB以上のメモリが必要とされています。Windowsではcmdstanpy用にmingw-gccなどUnix互換Cコンパイラが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python版は `python -m pip install prophet` で導入できます。READMEでは導入後にPython APIのクイックスタートへ進むよう案内しています。

## 変更履歴

- 2026-12-23: 初回登録

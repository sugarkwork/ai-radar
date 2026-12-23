---
name: "pykalman"
genre: "finance-quant"
url: "https://github.com/pykalman/pykalman"
repo: "pykalman/pykalman"
license: "unknown"
language: "Python"
created: "2012-08-06"
updated: "2026-04-20"
forks: 412
open_issues: 96
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 600
archived: false
stars: 1347
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:25:53.814731+00:00"
---

# pykalman

## 出来ること

- 公式READMEは、Python向けのKalmanフィルタ、Kalman smoother、Unscented Kalman Filter、EMによるパラメータ学習を案内し、欠損観測・逐次更新・square-root filterのコード例を掲載している。READMEが説明するのは状態推定機能であり、市場予測の精度や投資効果は確認できない。

## 目的・背景

- 時系列の状態推定を行うためのPythonライブラリ。

## 依存関係

- READMEの例ではNumPyを使用している。インストール時の依存関係の一覧はREADME本文に記載がない。

## 実行条件

- README記載の対応OSはmacOS、Linux、Windows 8.1以降。Python 3.10〜3.14とpipを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に従い、`pip install pykalman`でインストールする。`KalmanFilter`を作成し、`em(measurements, n_iter=5)`でパラメータ学習後、`filter(measurements)`または`smooth(measurements)`を呼び出す。

## 変更履歴

- 2026-12-23: 初回登録

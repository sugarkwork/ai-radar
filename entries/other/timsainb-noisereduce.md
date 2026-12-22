---
name: "noisereduce"
genre: "other"
url: "https://github.com/timsainb/noisereduce"
repo: "timsainb/noisereduce"
license: "MIT"
stars: 1888
language: "Jupyter Notebook"
created: "2019-03-06"
updated: "2025-08-19"
forks: 269
open_issues: 41
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37872
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:03:43.373271+00:00"
---

# noisereduce

## 出来ること

- 音声などの時間領域信号に対し、スペクトログラムから周波数ごとのノイズしきい値を推定してノイズを低減する。READMEは、しきい値を信号全体で一定にするstationary方式と、時間とともに更新するnon-stationary方式を説明している。

## 目的・背景

- READMEによると、手法はspectral gating（スペクトルゲーティング）に基づく。stationary方式はAudacityの説明を参考にしているが、完全な再現ではない。non-stationary方式は、信号イベントが現れる時間尺度を使ってノイズしきい値を設定する考え方を説明している。

## 依存関係

- READMEに依存パッケージの一覧は記載されていない。

## 実行条件

- READMEの例はPythonで、入力信号とサンプルレートを渡して処理する。OSや必要なPython・依存パッケージのバージョン条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install noisereduce`。Pythonで`scipy.io.wavfile`からWAVを読み込み、`import noisereduce as nr`の後、`nr.reduce_noise(y=data, sr=rate)`を実行し、返された配列をWAVとして保存する。READMEは既知のノイズ音声を渡さない場合、入力信号をノイズクリップとして扱うと説明している。

## 変更履歴

- 2026-12-22: 初回登録

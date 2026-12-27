---
name: "pyloudnorm"
genre: "other"
url: "https://github.com/csteinmetz1/pyloudnorm"
repo: "csteinmetz1/pyloudnorm"
license: "MIT"
stars: 805
language: "Python"
created: "2017-11-12"
updated: "2026-01-04"
forks: 81
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 49396
archived: false
flags: ["unverified"]
risk_notes: "READMEはラウドネス測定・正規化・ラウドネスレンジ測定を説明していますが、叫び声の検出機能は記載していません。ラウドネスの急上昇を叫び声判定に使う手順や有効性もREADMEでは確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124892344566583475"]
fetched_at: "2026-12-27T15:11:05.092073+00:00"
---

# pyloudnorm

## 出来ること

- PythonでITU-R BS.1770-4に基づくラウドネス測定を行います。音声のピーク正規化、目標ラウドネスへの正規化、EBU Tech 3342に基づくラウドネスレンジ測定にも対応するとREADMEに記載されています。

## 目的・背景

- 音声ファイルのラウドネスを測定・調整するためのライブラリです。ゲーティングのブロックサイズや周波数重み付けフィルターを変更できます。

## 依存関係

- READMEにはSciPyとNumPyが依存関係として挙げられています。利用例ではWAV読み込みにPySoundFileも使っています。

## 実行条件

- Pythonで利用し、pipまたはGitHubリポジトリからインストールします。READMEにはPythonの対応バージョンやOS要件の記載はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install pyloudnorm`でインストールします。
2. `soundfile`でWAVを読み込み、`pyloudnorm.Meter(rate)`を作成します。
3. `meter.integrated_loudness(data)`で統合ラウドネスを測定します。

## 変更履歴

- 2026-12-27: 初回登録

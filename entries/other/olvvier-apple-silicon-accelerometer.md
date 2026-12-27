---
name: "apple-silicon-accelerometer"
genre: "other"
url: "https://github.com/olvvier/apple-silicon-accelerometer"
repo: "olvvier/apple-silicon-accelerometer"
license: "MIT"
stars: 1267
language: "Python"
created: "2026-02-19"
updated: "2026-12-15"
forks: 66
open_issues: 12
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 6388
archived: false
flags: ["unverified"]
risk_notes: "README記載の実装・対応状況は作者の説明。実装の独立検証は行っていない。現時点でテスト済みとされるのはMacBook Pro M3 Proのみで、他のApple Silicon Macでの互換性は保証されない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/davidd_ai/status/2124777198037168316"]
fetched_at: "2026-12-27T09:59:36.796564+00:00"
---

# apple-silicon-accelerometer

## 出来ること

- READMEによると、Apple Silicon MacBook内のIMUから加速度と角速度を読み取り、加速度・角速度のサンプル取得、タイムスタンプ付き読み取り、バックグラウンドコールバック、サンプルレート設定、記録・再生、重力除去やローパス／ハイパスフィルター、ピーク検出を行える。READMEは加速度・角速度の読み取りを約800 Hzのネイティブデータから約100 Hzに間引く構成として説明している。音声を明瞭に復元できることは示されていない。

## 目的・背景

- READMEは、Apple SiliconのMacBookにSPU管理のMEMS加速度計・ジャイロスコープがあり、公開APIやフレームワークには公開されていないセンサーをIOKit HID経由で読むプロジェクトと説明している。作者はMacBook Pro M3 Proでのみテストしたと記載している。センサー振動から音声特徴を得られるか、音声認識に使えるかはREADMEで実証されていない。

## 依存関係

- READMEの導入例はPython 3の仮想環境、`pip install -e .[demo]`、およびmacOSのIOKit HIDアクセスを使う。ハードウェアセンサーの読み取りには通常root権限が必要と記載されている。

## 実行条件

- README記載のセンサー読み取り対象はApple Silicon MacBook（M2/M3/M4/M5との説明）で、テスト済みはMacBook Pro M3 Proのみ。READMEは他のApple Silicon Macで動く可能性はあるが保証しないとしている。センサーの存在確認はroot不要とされる一方、実データの読み取りは通常`sudo`が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/olvvier/apple-silicon-accelerometer`、`cd apple-silicon-accelerometer`、`python3 -m venv .venv && source .venv/bin/activate`、`pip install -e .[demo]`、`sudo .venv/bin/python3 motion_live.py`。

## 変更履歴

- 2026-12-27: 初回登録

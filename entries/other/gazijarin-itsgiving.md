---
name: "It's giving"
genre: "other"
url: "https://github.com/gazijarin/itsgiving"
repo: "gazijarin/itsgiving"
license: "MIT"
stars: 1220
language: "Python"
created: "2026-09-08"
updated: "2026-09-08"
forks: 155
open_issues: 9
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 35429
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120336217455702291"]
fetched_at: "2026-12-01T00:42:29.672948+00:00"
---

# It's giving

## 出来ること

- READMEによると、Webカメラ映像から顔の表情や手のポーズを判定し、対応するミーム画像を頭に重ねます。14種類の反応が記載され、Zoom、Meet、Teams、Discord、OBSなどから仮想カメラとして選択する方法も案内されています。画像の差し替えやポーズ追加も可能と説明されています。

## 目的・背景

- READMEでは、固定の表情しきい値が個人ごとの安静時の値に合わない問題に対し、v2で7秒間のキャリブレーションを行い、本人の安静時の平均と標準偏差を基準に表情を判定すると説明しています。これは作者の説明で、独立した実機評価は確認していません。

## 依存関係

- READMEはrequirements.txtによる依存パッケージのインストールを案内しています。MediaPipeモデル3個（約15 MB）は初回実行時に自動取得されると記載されています。依存関係の固定とNumPy・OpenCVの組み合わせに関する注意もあります。

## 実行条件

- README記載の対応Pythonは3.11または3.12です。仮想カメラを使う場合、macOSはOBS Studioを一度起動して終了、WindowsはOBS Studioまたは仮想カメラインストーラー、Linuxはv4l2loopbackの導入手順が示されています。会議アプリより先にツールを起動するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、Python 3.11または3.12の仮想環境を作成し、`pip install -r requirements.txt`を実行してから、`python its_giving.py`でプレビューと仮想カメラを起動します。プレビューのみなら`python its_giving.py --no-vcam`、キャリブレーションは`python its_giving_v2.py --calibrate`を実行します。

## 変更履歴

- 2026-12-04: 初回登録

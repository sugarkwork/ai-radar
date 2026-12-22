---
name: "Low-Cost Robot Arm"
genre: "other"
url: "https://github.com/AlexanderKoch-Koch/low_cost_robot"
repo: "AlexanderKoch-Koch/low_cost_robot"
license: "MIT"
language: "Python"
created: "2024-03-22"
updated: "2024-09-21"
forks: 303
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37773
archived: false
flags: ["unverified"]
risk_notes: "部品価格はREADME記載時点の目安で、現在の価格や入手性は未確認です。記載された組み立て・制御手順の実用性と再現性も未確認です。"
stars: 3434
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:20:26.262644+00:00"
---

# Low-Cost Robot Arm

## 出来ること

- Dynamixelサーボを使った低価格ロボットアームの部品・組み立て資料と制御用ファイルを提供します。READMEには、フォロワーアームを単体で組み立てる構成と、リーダーアームで操作する構成、MuJoCoの基本シミュレーションが案内されています。衣服をたためるという記述は作者による説明で、独立した性能確認ではありません。

## 目的・背景

- READMEでは、ロボット学習に適した低価格アームとして説明されています。フォロワーアームはXL430とXL330サーボ、リーダーアームはXL330サーボを使用する構成です。

## 依存関係

- READMEに記載された制御用依存関係はDynamixel SDK（`pip install dynamixel-sdk`）です。

## 実行条件

- READMEは、サーボドライバーボードをコンピューターに接続する手順についてLinuxとmacOSで動作するはずだと記載しています。Python制御スクリプトのデバイス名は環境に応じて調整が必要な場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `hardware/follower/stl` のSTLを印刷します。READMEでは、グリッパーの可動部のみサポート材が必要とされています。
2. サーボドライバーボードをコンピューターに接続し、デバイス名を確認します（macOSの例は `ls /dev/tty.*`）。
3. Dynamixel Wizardでモーターを1台ずつスキャンし、全モーターのボーレートを1Mに設定します。サーボIDは肩から1、グリッパーを5（肘から手首の延長部を使う場合は6）にします。
4. ベースを除いてアームを組み立て、サーボの取り付け位置とサーボホーンの初期位置を確認してから配線・ベースを取り付けます。
5. 電圧レギュレーターを接続し、XL330の入力電圧をDynamixel Wizardで確認しながら調整して5Vにします。
6. リーダーアームの組み立てはREADME記載の部品表と説明に従います。`teleoperation.py`でアームをテストできますが、デバイス名の調整が必要な場合があります。シミュレーションは `simulation.py` で起動します。

## 変更履歴

- 2026-12-22: 初回登録

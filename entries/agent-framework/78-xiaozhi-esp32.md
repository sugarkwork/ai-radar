---
name: "XiaoZhi ESP32"
genre: "agent-framework"
url: "https://github.com/78/xiaozhi-esp32"
flags: ["unverified"]
risk_notes: "READMEは138のボードディレクトリと171のリリースバリアントを挙げているが、個別のボードで機能がどこまで使えるかはこの資料だけでは確定できない。"
repo: "78/xiaozhi-esp32"
stars: 34897
forks: 8560
open_issues: 728
size_kb: 12953
language: "C++"
created: "2024-08-31"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 80
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135011346702094504"]
fetched_at: "2026-12-21T16:34:14.995069+00:00"
---

# XiaoZhi ESP32

## 出来ること

- 公式READMEによると、QwenやDeepSeekなどの大規模モデルを使う音声対話の入口として動作し、MCP経由で複数端末を制御する。対応ボードではカメラ映像入力やOLED/LCD表示を利用できる。READMEは対応ボードディレクトリ138件、リリースバリアント171件と記載している。

## 目的・背景

- 音声インタラクションを入口に、大規模モデルの機能を利用し、MCPで端末や外部機能を制御するプロジェクト。ここに記載した機能と対応範囲は公式READMEの説明に基づく。

## 依存関係

- 開発にはESP-IDF v6.0.1以降が必要で、READMEはrelease/v6.1ブランチを推奨している。ESP-IDF 5.xは非対応。開発環境としてCursorまたはVSCodeとESP-IDFプラグインが挙げられている。

## 実行条件

- README記載の対応チップはESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-S3、ESP32-P4。ESP32-S31のビルドにはESP-IDF 6.1以降が必要。通信方式はWebSocketまたはMQTT + UDP。個別機能のボード別条件はREADME本文だけではすべて確認できない。

対応言語: READMEはインターフェース言語が39言語と述べるが、対象言語の一覧および音声認識・生成ごとの対応言語は提示された本文では確認できない。（出典: https://github.com/78/xiaozhi-esp32）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発環境を作らずに始める場合、READMEは書き込み用ファームウェアの利用を初心者向けに推奨し、公式フラッシュ手順書を案内している: https://docs.xiaozhi.me/en/firmware/flashing.html。開発する場合は必要なESP-IDFの版を用意し、プロジェクトをビルドする。READMEはSDK切替後にESP-IDFディレクトリで `git submodule update --init --recursive`、環境スクリプトの読み込み、プロジェクトで `idf.py fullclean` を行うよう記載している。実機での動作は未確認。

## 変更履歴

- 2026-12-22: 初回登録

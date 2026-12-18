---
name: "ESP32-CAM_MJPEG2SD"
genre: "other"
url: "https://github.com/s60sc/ESP32-CAM_MJPEG2SD"
repo: "s60sc/ESP32-CAM_MJPEG2SD"
license: "AGPL-3.0"
stars: 1822
language: "C++"
created: "2020-02-06"
updated: "2026-12-16"
forks: 384
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 100
size_kb: 15950
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・性能・手順は作者の説明です。独立した動作確認や実用上の再現性は未確認です。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/dextune/status/2121890952164135006"]
fetched_at: "2026-12-18T08:17:29.983955+00:00"
---

# ESP32-CAM_MJPEG2SD

## 出来ること

- 公式READMEでは、ESP32/ESP32S3と対応カメラでJPEGフレームをAVIとしてSDカードに記録し、ブラウザーへMJPEGストリームとして再生するアプリと説明されています。カメラによる動体検知、PIR・レーダー・加速度センサーによる録画開始、連続録画、I2S/PDMマイクの音声記録、MQTTとHome Assistantによる制御なども挙げています。これらはREADMEに記載された機能です。

## 目的・背景

- READMEは、動体検知または連続録画による映像取得を用途として挙げ、セキュリティカメラ、野生動物の観察、ロケット飛行の記録、FPV車両の制御などを例示しています。作者による性能表もありますが、記載された機材・SDカード・設定での測定値であり、一般的な性能保証ではありません。

## 依存関係

- READMEの導入手順ではArduino IDEとarduino-esp32 coreを使用します。コンパイルには少なくともv3.1.1が必要と記載され、コンパイルエラー時にはIDEのBoards Managerで最新のv3.xへ更新するよう案内しています。

## 実行条件

- READMEではESP32またはESP32S3、対応カメラ、SDカードを前提としています。ESP32はPSRAMを有効にし、Partition schemeに「Minimal SPIFFS (...)」を選択、ESP32S3は「8M with spiffs (...)」または「16MB(3MB APP...)」を選択するよう記載されています。作者はESP32では機能によってヒープ不足になり得るため、より良い機能・性能にはESP32S3を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubのファイルをArduino IDEのスケッチフォルダーへダウンロードし、アプリケーションフォルダー名から「-master」を除きます。
2. `ESP32-CAM_MJPEG2SD.h`で使用するカメラモデルを1つ選択します。README記載の既定例はESP32 Camが`CAMERA_MODEL_AI_THINKER`、Freenove ESP32S3 Camが`CAMERA_MODEL_FREENOVE_ESP32S3_CAM`です。
3. 必要な任意機能があれば、同ヘッダーの該当する`INCLUDE_*`を`true`にします。
4. ESP32またはESP32S3 Dev Moduleを選び、PSRAMを有効にして、README指定のPartition schemeでコンパイルします。
5. 初回起動時はWi-Fi APモードで起動します。SSID `ESP-CAM_MJPEG_...`に接続し、`192.168.4.1`のWebページでルーターとパスワードを設定します。

## 変更履歴

- 2026-12-18: 初回登録

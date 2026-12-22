---
name: "OCR Server"
genre: "other"
url: "https://github.com/riddleling/iOS-OCR-Server"
flags: ["unverified"]
risk_notes: "READMEは無制限利用と完全なプライバシーをうたう。処理速度、認識精度、連続稼働時間の測定値は記載されていない。LAN経由のHTTP通信における認証・暗号化の条件は添付READMEでは確認できない。"
repo: "riddleling/iOS-OCR-Server"
stars: 2109
forks: 191
open_issues: 0
size_kb: 5708
language: "Swift"
created: "2025-08-01"
updated: "2026-11-23"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2134861920452960317"]
fetched_at: "2026-12-21T12:38:08.311247+00:00"
---

# OCR Server

## 出来ること

- iPhone上でApple Visionを利用したOCRサービスを起動し、同一ネットワークのブラウザーやAPIから画像を送信できる。READMEによると、uploadは認識テキストと文字領域の座標を返す。iOS 26以降では文書の段落認識をWeb画面またはdocOCR APIで利用できる。

## 目的・背景

- 作者はクラウドに画像を送らず、iPhoneをローカルOCRサーバーとして利用することを目的としている。認識結果を既存のアプリケーションに組み込むAPI例も掲載されている。

## 依存関係

- OCRにはApple Vision Frameworkを使用する。READMEのPythonアップロード例にはrequests、座標描画例にはPillow、opencv-python、numpyも使用する。これらはクライアント側の作例の依存関係。

## 実行条件

- iPhoneでアプリを起動し、クライアントを同一ネットワークに接続する。段落認識はiOS 26以降が必要。作者は継続稼働のためGuided Accessを有効にして画面を点灯させておくよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. iPhoneでアプリを起動する。
2. 同一ネットワークのPCで表示されたIPアドレスを開く。
3. 画像をアップロードする。
4. APIを使う場合は `curl -H "Accept: application/json" -X POST http://<YOUR IP>:8000/upload -F "file=@01.png"` を実行する。
5. iOS 26以降の段落認識にはエンドポイントを `/docOCR` に変更する。

## 変更履歴

- 2026-12-22: 初回登録

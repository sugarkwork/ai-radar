---
name: "Camera to 3D"
genre: "3d-motion"
url: "https://github.com/ahujasid/camera-to-blender"
repo: "ahujasid/camera-to-blender"
flags: ["unverified"]
risk_notes: "生成時間は作者の目安。Tripo3D・Gemini・ngrokの料金や利用上限はREADMEでは不明。"
stars: 1541
forks: 185
open_issues: 0
size_kb: 31
language: "JavaScript"
created: "2026-09-03"
updated: "2026-09-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134838768888914392"]
fetched_at: "2026-12-21T08:33:57.161869+00:00"
---

# Camera to 3D

## 出来ること

- スマートフォンまたはノートPCのカメラで撮影し、写真を確認して3Dモデルを生成、Blenderへ送信する。Geminiによる背景除去は任意。

## 目的・背景

- 実物の写真から生成したモデルをBlenderへ取り込むためのWebアプリとアドオン。READMEでは生成待ち時間を約30〜60秒としている。

## 依存関係

- Python 3.10以上、Blender 3.0以上、Tripo3D APIキーが必要。背景除去には任意でGemini APIキーを使用。スマートフォン利用時はHTTPS用にngrokを使用する。

## 実行条件

- Blenderを開いているPCでサーバーを起動する。スマートフォンではngrokのHTTPS URLを使用。PCのWebカメラのみならngrokは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -r requirements.txt` を実行し、`.env.example` を `.env` にコピーして `TRIPO_API_KEY` を設定する。必要なら `GEMINI_API_KEY` も設定する。
2. `uvicorn relay_server:app --host 0.0.0.0 --port 8000` を起動する。
3. スマートフォン利用時は別ターミナルで `ngrok http 8000` を実行する。
4. Blenderに `ws_import_addon.zip` をインストールして有効化する。WS Importパネルに `wss://<ngrokホスト>/ws?client=blender` を入力してConnectを押す。PCのみなら `ws://localhost:8000/ws?client=blender` を使用する。
5. Webアプリで撮影、確認、生成後にSend to Blenderを押す。

## 変更履歴

- 2026-12-22: 初回登録

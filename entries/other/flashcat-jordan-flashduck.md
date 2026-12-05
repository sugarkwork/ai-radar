---
name: "Flashduck"
genre: "other"
url: "https://github.com/FlashCat-Jordan/Flashduck"
flags: ["unverified"]
risk_notes: "READMEでは音声ファームウェアをMIT、DuckClawをCC BY-NC-SAと説明しています。リポジトリのライセンス表示だけでは、各構成のライセンスを判断できません。"
repo: "FlashCat-Jordan/Flashduck"
stars: 187
forks: 8
open_issues: 0
size_kb: 11196
language: "C"
created: "2026-10-31"
updated: "2026-11-17"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119603379357839771"]
fetched_at: "2026-11-22T16:08:45.693084+00:00"
---

# Flashduck

> 出典の確認日時: 2026-11-22 16:08 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ESP32-S3と6個のサーボで動くデスクトップロボットです。READMEでは、歩行や首・くちばしの動作、画面の表情、任意のカメラによる視覚入力を紹介しています。音声交互作用版と端側Agent「DuckClaw」は別システムで、同時には動作しません。

## 目的・背景

- 既存の六舵機ハードウェアを使い、3Dプリント外装とファームウェアを組み合わせてロボットを製作・改造するプロジェクトです。READMEは、DuckClawでモデルが関節角度を決めて姿勢を作る構成も説明しています。

## 依存関係

- 音声版のビルドにはESP-IDF 6.0.1以降、Python 3、データ通信可能なUSB-Cケーブルが必要とREADMEにあります。音声版はデバイス側クライアントで、xiaozhi.meまたは自前のxiaozhi-esp32-serverなどの音声バックエンドが必要です。DuckClawは別構成で、モデルサービスを設定できます。

## 実行条件

- 対象主控はESP32-S3です。音声版の例では `firmware/voice` でESP-IDFの環境を読み込み、`scripts/build.py` からビルド・書き込み用バイナリを作成し、esptoolで書き込む手順が示されています。READMEにはDuckClaw用のビルド例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリをcloneして `firmware/voice` に移動し、ESP-IDF 6.0.1以降の環境を読み込みます。`python3 scripts/build.py flashduck --name flashduck --language zh-CN --wake-word wn9_xiaoyaxiaoya_tts2` を実行し、生成された `build/merged-binary.bin` をesptoolでESP32-S3へ書き込みます。組立では公式六舵機DIYキットとMakerWorld掲載の外装モデルを使う手順が案内されています。

## 変更履歴

- 2026-12-05: 初回登録

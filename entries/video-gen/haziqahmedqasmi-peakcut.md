---
name: "PeakCut"
genre: "video-gen"
url: "https://github.com/haziqahmedqasmi/PeakCut"
flags: ["unverified"]
risk_notes: "クラウドAIの利用料金は別途発生しうる。1時間あたり約4リクエストは作者の目安。投稿には独自の開発者アプリ設定が必要。対応言語のうち日本語は不明。"
repo: "haziqahmedqasmi/PeakCut"
stars: 2369
forks: 705
open_issues: 36
size_kb: 13653
language: "Python"
created: "2026-11-14"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 47
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122204265813016707"]
fetched_at: "2026-12-21T14:55:03.991887+00:00"
---

# PeakCut

## 出来ること

- 作者によると、YouTube・Twitch・Kickのリンクやアップロード動画から見どころを抽出し、9:16の字幕・フック付きクリップを生成する。ライブ配信の録画中の切り抜きや、接続したSNSへの予約・自動投稿にも対応する。

## 目的・背景

- 長尺動画や配信を短い縦型動画に再編集する自ホスト型ツール。peakcut.liveとは提供機能や運用条件が異なる。自ホスト版のライブ録画にはコンピューターの稼働が必要。

## 依存関係

- Python 3.10以上、ffmpeg、JSONを返せるチャットモデルが必要。OllamaやLM StudioのローカルモデルはAPIキー不要とREADMEに記載。クラウドAIは利用量に応じて提供元への支払いが必要になる場合がある。

## 実行条件

- Windows・macOS・Linux向けの導入手順がある。初回起動時に約480 MBの音声認識モデルを取得する。共有サーバーではPEAKCUT_ACCOUNTS=1を設定する。SNS投稿には各サービスの開発者アプリを用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上とffmpegを用意する。
2. `git clone https://github.com/haziqahmedqasmi/PeakCut C:\peakcut` を実行する（macOS/Linuxでは保存先を `~/peakcut` にする）。
3. 保存先に移動し、`pip install -r requirements.txt` を実行する。
4. `python -m studio.server` で起動する。
5. ダッシュボードのAI画面でサービスとモデルを選択し、必要なキーを入力して Save and test を押す。

## 変更履歴

- 2026-12-22: 初回登録

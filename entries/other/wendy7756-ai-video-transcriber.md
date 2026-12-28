---
name: "AI Video Transcriber"
genre: "other"
url: "https://github.com/wendy7756/AI-Video-Transcriber"
repo: "wendy7756/AI-Video-Transcriber"
license: "Apache-2.0"
language: "Python"
created: "2025-08-28"
updated: "2026-12-28"
forks: 446
open_issues: 12
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 5
size_kb: 2360
archived: false
flags: ["unverified"]
risk_notes: "投稿の「100+言語で自動認識」は、提供されたREADME本文では確認できません。README本文が途中までのため、文字起こし対応言語の範囲も不明です。"
stars: 3487
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/0xGky/status/2130533146995388596"]
fetched_at: "2026-12-28T18:57:01.881741+00:00"
---

# AI Video Transcriber

## 出来ること

- YouTube、TikTok、Bilibili、Apple Podcasts、SoundCloudなど30以上のプラットフォームのURL、または音声・動画・テキストのローカルファイルを入力できます。字幕がある場合は字幕を抽出し、ない場合はFaster-Whisperで文字起こしします。テキストの誤字修正・文の補完・段落分け、翻訳、11言語での要約にも対応するとREADMEに記載されています。

## 目的・背景

- 動画やポッドキャストの文字起こし、要約、保存を行うツールとしてREADMEで説明されています。

## 依存関係

- README記載の前提条件はPython 3.11以上、YouTube利用時のDeno 2.x、音声抽出・動画結合・アップロードメディアの正規化に使うFFmpegです。テキスト処理にはローカルのチャットモデルまたはクラウドプロバイダーのAPIキーを任意で利用できます。

## 実行条件

- READMEには自動インストール、Docker、手動インストールの手順があり、起動例は `python3 start.py` です。テキスト処理のモデルはローカルまたはクラウドから設定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例では、Python仮想環境を作成して有効化し、`pip install -r requirements.txt` を実行、FFmpegをインストールした後、`python3 start.py` で起動します。

## 変更履歴

- 2026-12-28: 初回登録

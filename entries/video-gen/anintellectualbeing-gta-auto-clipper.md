---
name: "GTA Auto Clipper"
genre: "video-gen"
url: "https://github.com/AnIntellectualBeing/GTA-Auto-Clipper"
repo: "AnIntellectualBeing/GTA-Auto-Clipper"
license: "MIT"
stars: 192
language: "JavaScript"
created: "2026-11-17"
updated: "2026-11-26"
forks: 65
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 54
size_kb: 8997
archived: false
flags: ["unverified"]
risk_notes: "対応字幕言語は英語音声とローマ字表記のヒンディー語音声です。その他の言語や未対応スクリプトのヒンディー語は字幕なしとREADMEに記載されています。YouTube検索・ライブチャット採点にはYouTube Data APIキーが必要です。録画・編集・公開の権利許諾は利用者が確認する必要があります。字幕がプラットフォームの制限を避けるというREADMEの効果説明は独立検証されていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2124038854365868118"]
fetched_at: "2026-12-26T09:56:15.868670+00:00"
---

# GTA Auto Clipper

## 出来ること

- YouTubeのライブ配信候補を検索し、配信映像を確認してから録画します。既定ではライブチャットの反応で見どころを選び、チャットが利用できない・メッセージがない場合は音声と発話を使います。選択した場面を9:16のMP4クリップにし、発話に合わせて単語ごとに表示する字幕とJSONメタデータを`output/`へ保存します。字幕は英語音声を英語で、ヒンディー語音声をローマ字表記のHinglishで扱い、その他または判定できない言語では付きません。クリップ生成時に投稿は行いません。

## 目的・背景

- ライブゲーム配信から高エネルギーな場面を抽出し、縦型クリップを作成するためのツールです。READMEは、検索結果の`viewCount`順が現在の同時視聴者数を確実に示すものではないため、候補を開いて確認するよう説明しています。配信映像に実際のゲームプレイが映っていることを目視確認し、録画・編集・公開に必要な権利と許諾を利用者が確保する責任があるとしています。

## 依存関係

- README記載の要件はPython 3.10以降、PATH上のFFmpeg、Node.jsまたはDenoです。`--crop`の顔検出にはOpenCVが必要で、初回の音声モデル取得には安定した接続が必要です。ライブ検索と任意のライブチャット採点にはYouTube Data APIキーを設定します。

## 実行条件

- READMEのインストール例は仮想環境を作成して有効化し、`pip install -r requirements.txt`を実行します。配信候補の検索例は`python find_streams.py "GTA 6" --max 25 --json`です。候補を開いて実際のゲーム映像を確認した後、`python clip.py "https://www.youtube.com/watch?v=VIDEO_ID" --gameplay-confirmed --max-seconds 0 --clip-len 30 --lead-in 6 --top 2`で録画を開始できます。`--max-seconds 0`はCtrl+Cで止めるまで実行し、既定の先行時間は6秒です。ローカル動画のテスト例は`python clip.py --file "C:\videos\gameplay.mp4" --test --clip-len 30`です。

対応言語: 字幕生成は英語音声を英語字幕、ヒンディー語音声をローマ字表記のHinglish字幕として扱う。その他または判定不能な言語、および認識器が未対応スクリプトで返すヒンディー語には字幕なし。（出典: https://github.com/AnIntellectualBeing/GTA-Auto-Clipper）
日本語対応: 日本語字幕はREADMEで対応言語として記載されていません。非対応と明示されてはいないため、日本語対応は不明です。（出典: https://github.com/AnIntellectualBeing/GTA-Auto-Clipper）

## 最短手順

- 1. Python 3.10以降、FFmpeg、Node.jsまたはDenoを用意し、READMEの手順で仮想環境と依存関係を設定します。
2. 必要なら`YOUTUBE_API_KEY`を設定し、`python find_streams.py "GTA 6" --max 25 --json`で候補を検索します。
3. 候補の配信映像を開き、実際のゲームプレイが表示されていることを確認します。
4. `--gameplay-confirmed`を付けて`clip.py`を実行し、停止後に`output/`のMP4とJSONを確認します。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "videogrep"
genre: "video-gen"
url: "https://github.com/antiboredom/videogrep"
repo: "antiboredom/videogrep"
license: "unknown"
stars: 3469
language: "Python"
created: "2014-05-27"
updated: "2024-04-19"
forks: 262
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 42616
archived: false
flags: ["unverified"]
risk_notes: "元投稿は「任意の発話語からスーパー カットを作る」と紹介していますが、READMEでは字幕ファイルまたは文字起こしが必要です。音声認識を使う場合の既定Voskモデルは小型英語モデルと記載されており、他言語利用には対応モデルの指定が必要です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Y0urDumble/status/2125972904550523072"]
fetched_at: "2026-12-31T21:03:44.833697+00:00"
---

# videogrep

## 出来ること

- 動画・音声と対応する字幕または文字起こしを検索し、検索語に該当する箇所のスーパー カットを作成できます。正規表現検索、文単位／語句単位の検索、クリップ数上限、順序のランダム化、前後の余白、個別クリップ出力に対応。mpv用EDL、M3U、Final Cut Proタイムライン互換XMLも出力できます。

## 目的・背景

- 動画や音声内の会話を検索し、該当箇所をまとめた映像を作るコマンドラインツールとしてREADMEで説明されています。

## 依存関係

- 文字起こし機能にはVoskを別途インストールします。字幕・文字起こしの生成にはVosk、Pocketsphinxなどの外部ツールを利用できます。プレビューにはmpvが必要です。READMEではMoviePyとVoskを利用して構築したと記載されています。

## 実行条件

- README記載の対応Pythonバージョンは3.6〜3.10です。pipでvideogrepをインストールして利用します。音声認識の既定Voskモデルは小型英語モデルで、別言語のモデルを使う場合はモデルフォルダを指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install videogrep` を実行します。文字起こしを使う場合は `pip install vosk` も実行します。
2. 字幕ファイルを使う場合、入力メディアと字幕のファイル名を拡張子を除いて一致させます。
3. `videogrep --input path/to/video.mp4 --search 'search phrase'` を実行します。
4. 音声認識から文字起こしする場合は `videogrep -i vid.mp4 --transcribe` を実行します。別のVoskモデルを使う場合は `--model path/to/model/` を追加します。

## 変更履歴

- 2026-12-31: 初回登録

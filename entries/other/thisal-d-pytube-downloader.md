---
name: "PyTube Downloader"
genre: "other"
url: "https://github.com/thisal-d/pytube-downloader"
repo: "thisal-d/pytube-downloader"
license: "MIT"
language: "Python"
created: "2024-03-27"
updated: "2026-12-03"
forks: 109
open_issues: 6
commit_cadence: "weekly"
size_kb: 239227
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・導入手順は独立検証していない。画質、同時ダウンロードなどの実用性・再現性は未確認。READMEは利用者向けUIの対応言語として英語、中国語、シンハラ語、タミル語、ロシア語を列挙しており、日本語対応は記載されていない（非対応かどうかは不明）。"
stars: 783
commits_30d: 4
commits_90d: 13
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ruyi3699/status/2121031286881911265"]
fetched_at: "2026-12-08T21:48:35.331184+00:00"
---

# PyTube Downloader

## 出来ること

- 公式READMEによると、YouTubeの単体動画またはプレイリストのダウンロードを行うデスクトップアプリ。複数形式（MP4、MP3など）と144p〜8Kの画質選択、進捗表示、同時ダウンロード、設定に基づく自動ダウンロード、保存ファイルのフォルダ整理を機能として挙げている。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、YouTube動画やプレイリストを扱う、シンプルで使いやすいアプリとして紹介している。READMEには個人利用向けとの注意があり、YouTubeの利用規約と権利者の権利を尊重するよう記載されている。

## 依存関係

- README記載の技術要素はPython 3.10以降、tkinter、customtkinter、pytubefix、pillow、pyautogui、pystray、pyperclip、ctkchart。hPyTとwin11toastは任意。動画・音声処理にはFFmpegを使用する。

## 実行条件

- READMEはWindows、Linux、macOS対応と記載。推奨導入手順はリポジトリをcloneし、pip install -e . を実行すること。FFmpegはLinux/macOSではPATH上のものを利用し、Windowsではffmpeg.exeをリポジトリ内のffmpeg/へ置く。設定は.env.exampleを.envにコピーして必要に応じて編集し、python main.pyまたはpytube-downloaderで起動する。

対応言語: アプリUIの対応言語として英語、中国語、シンハラ語、タミル語、ロシア語をREADMEが列挙。（出典: https://github.com/thisal-d/pytube-downloader）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順：1) git clone https://github.com/Thisal-D/PyTube-Downloader.git 2) cd PyTube-Downloader 3) pip install -e . 4) FFmpegを用意する（Windowsではffmpeg.exeをffmpeg/へ配置）5) .env.exampleを.envにコピーして設定 6) python main.pyを実行する。画面でYouTube動画またはプレイリストのURLを貼り、単体動画かプレイリストモードを選択し、形式・画質を選んでDownloadを押す。README記載の手順であり、実用性・再現性は未確認。

## 変更履歴

- 2026-12-08: 初回登録

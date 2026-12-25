---
name: "AutoCut"
genre: "video-gen"
url: "https://github.com/mli/autocut"
repo: "mli/autocut"
stars: 7896
forks: 837
open_issues: 21
size_kb: 831
language: "Python"
created: "2022-10-28"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 26
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/JackyPengcnm/status/2133519222928036093"]
fetched_at: "2026-12-25T05:21:25.523528+00:00"
---

# AutoCut

## 出来ること

- 動画からSRT字幕とMarkdownを生成し、残したい文を選択して該当区間を切り出せる。複数動画の結合、字幕の編集、フォルダーの監視にも対応すると作者は説明している。

## 目的・背景

- 録画やインタビューの粗編集を字幕テキストから行い、映像編集ソフトでの手作業を減らすためのツール。

## 依存関係

- PythonパッケージとFFmpegを使用する。READMEではWhisper系の転写バックエンドと、選択可能なfaster-whisper、OpenAI API、MLXの導入方法を説明している。

## 実行条件

- READMEにはUbuntu/Debian、Arch Linux、macOS、Windows向けのFFmpeg導入例がある。MLXはApple Silicon Mac向け。DockerのGPU版にはNvidia GPUと対応ドライバーが必要。OpenAI API使用時はOPENAI_API_KEYを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いFFmpegを用意し、`pip install autocut-sub` で導入する。`autocut -t 22-52-00.mp4` で字幕とMarkdownを生成する。Markdownで残す文を選択し、`autocut -c 22-52-00.mp4 22-52-00.srt 22-52-00.md` で切り出す。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "FluxClip"
genre: "mcp-server"
url: "https://github.com/shahid2866/fluxclip"
repo: "shahid2866/fluxclip"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEにある「90+ languages」「much better」などの性能表現はプロジェクト側の説明で、独立した検証結果は確認していない。READMEに記載された機能・手順の実用性や再現性も未確認。"
stars: 3
forks: 2
open_issues: 0
size_kb: 182
language: "Python"
created: "2026-10-11"
updated: "2026-10-11"
archived: false
commits_30d: 0
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137424877208703068"]
fetched_at: "2026-12-28T15:38:29.289670+00:00"
---

# FluxClip

## 出来ること

- 長尺動画から縦型などの短尺クリップを作るCLIツール。READMEでは、faster-whisperまたはOpenAI Whisper APIによる文字起こし、文単位の区切り、AIまたはオフラインヒューリスティックによる候補選定、話者追跡、字幕、見出し、結果一覧HTMLの出力を案内している。MP4、SRT、サムネイル、JSON等を出力する説明もある。MCPサーバーとしてClaude Desktop、Claude Code、Cursor等から使う手順も掲載。機能や性能の記述はREADME上の説明で、独立検証は未実施。

## 目的・背景

- READMEは、OpusClip系の動画切り抜きツールに代わる無料のセルフホスト型ツールとして紹介している。

## 依存関係

- READMEの基本要件はPython 3.10以上とFFmpeg。Studioを実行する手順ではNode.js 20以上も必要とされている。文字起こしや候補選定の方式により、faster-whisper、OpenAI Whisper API、Claude、OpenAI互換API、Ollama等を利用する説明がある。

## 実行条件

- README記載の基本CLI導入は `pip install "fluxclip[all] @ git+https://github.com/shahid2866/fluxclip"`。実行例は `fluxclip run podcast.mp4 -n 5 --min 20 --max 60`。MCPサーバーは `fluxclip mcp` または `fluxclip-mcp` で起動する手順がある。APIキーなしのオフラインヒューリスティックも案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上とFFmpegを用意し、README記載のpipコマンドで導入して `fluxclip run podcast.mp4 -n 5 --min 20 --max 60` を実行する。AIプロバイダーを使う場合は対応するキー等を設定する。APIキーなしではオフラインヒューリスティックを使う説明がある。

## 変更履歴

- 2026-12-28: 初回登録

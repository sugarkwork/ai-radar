---
name: "YouTube Transcript Server"
genre: "mcp-server"
url: "https://github.com/kimtaeyoon83/mcp-server-youtube-transcript"
repo: "kimtaeyoon83/mcp-server-youtube-transcript"
license: "MIT"
stars: 620
language: "TypeScript"
created: "2024-11-29"
updated: "2026-12-17"
forks: 104
open_issues: 16
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 8
size_kb: 119
archived: false
flags: ["unverified"]
risk_notes: "広告・スポンサー表現の除去はチャプターマーカーに基づく機能としてREADMEに記載されており、除去精度や実際の動作は独立確認していない。投稿文の「無料」や他のMCPとの連携結果も確認対象外。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/777iiikk/status/2132003253676126365"]
fetched_at: "2026-12-27T04:10:45.173514+00:00"
---

# YouTube Transcript Server

## 出来ること

- YouTube動画、Shorts、動画IDを指定して字幕・文字起こしを取得できるMCPサーバー。言語コードを指定でき、指定言語がない場合は利用可能な言語へ自動フォールバックする。タイムスタンプ出力と、チャプターマーカーに基づく広告・スポンサー表現のフィルタリング（既定で有効）にも対応するとREADMEに記載されている。

## 目的・背景

- 動画字幕への直接アクセスをMCPツールとして提供する。投稿者は海外動画の字幕抽出や口播広告の除去用途を述べているが、その精度や成果は独立確認していない。

## 依存関係

- 字幕取得には外部依存関係がないとREADMEに記載。任意のanalyze_video機能にはTwelveLabs APIキーが必要。YouTube側の取得制限時にApify経由で再試行する設定もあり、その場合はApifyアカウントに課金されるとREADMEに記載されている。

## 実行条件

- 開発時の前提条件はNode.js 18以上とnpmまたはyarn。READMEにはClaude Desktop向けのnpx設定例がある。analyze_videoは任意機能でTwelveLabs APIキーを要し、YouTube視聴ページURLではなく直接動画URLが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Desktop設定例で、`mcpServers.youtube-transcript` の `command` を `npx`、`args` を `["-y", "@kimtaeyoon83/mcp-server-youtube-transcript@0.1.2"]` に設定する。`get_transcript` にYouTube URLまたは動画IDを渡し、必要に応じて `lang`、`include_timestamps`、`strip_ads` を指定する。

## 変更履歴

- 2026-12-27: 初回登録

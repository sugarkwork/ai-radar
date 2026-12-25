---
name: "simon-skills"
genre: "video-gen"
url: "https://github.com/trustfuture/simon-skills"
flags: ["unverified"]
risk_notes: "作者は macOS で実測したと記載。Linux は動作見込みにとどまり、Windows の動作条件は不明。投稿の「一句話出片」は README 上で調査・素材準備・環境設定を含む複数工程を伴う。作者の80期以上という実績は独立確認していない。"
repo: "trustfuture/simon-skills"
stars: 611
forks: 111
open_issues: 0
size_kb: 41861
language: "JavaScript"
created: "2026-09-20"
updated: "2026-10-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136227928425861453"]
fetched_at: "2026-12-25T04:19:53.783449+00:00"
---

# simon-skills

## 出来ること

- 調査長編（10分以上）と白板解説（約2分）の動画制作を支援する。README では資料調査、台本、音声合成、映像、字幕、横縦の表紙、投稿文案、品質確認までを扱う。自動投稿は行わない。

## 目的・背景

- 顔出しをせずに動画を制作するための Skill 集。調査長編は出典台帳と実素材の組み合わせ、白板解説は逐筆アニメーションを中心とする。作者は自身のアカウントで80期以上に使用したと説明している。

## 依存関係

- 調査長編は Node、固定バージョンの Remotion、FFmpeg、Python、火山エンジン TTS の認証情報。白板解説は Node、FFmpeg、Playwright、codex CLI、同 TTS の認証情報。共通工程の video-common を両 Skill と同階層に配置する。

## 実行条件

- Claude Code と Codex はローカルの skills ディレクトリに配置する。ほかのローカル Agent はファイル読み書きと shell 実行が必要と作者は説明。macOS は作者による実測、Linux は未確認。各 Skill の .env に TTS 認証情報を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを clone し、skills 配下の investigation-video、whiteboard-video、video-common を Claude Code の ~/.claude/skills または Codex の ~/.codex/skills に同階層でシンボリックリンクする。各 Skill の README に従って環境と .env を設定し、対話で調査動画または白板動画の題材を指定する。

## 変更履歴

- 2026-12-25: 初回登録

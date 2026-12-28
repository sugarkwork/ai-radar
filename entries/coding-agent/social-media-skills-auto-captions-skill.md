---
name: "Auto Captions Skill"
genre: "coding-agent"
url: "https://github.com/social-media-skills/auto-captions-skill"
repo: "social-media-skills/auto-captions-skill"
license: "MIT"
stars: 19
language: "Python"
created: "2026-11-11"
updated: "2026-11-11"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 11389
archived: false
flags: ["unverified"]
risk_notes: "機能、所要時間、対応環境に関する記述はREADMEに基づく作者側の説明で、独立した実機検証はしていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AIExplorerTim/status/2125380196807356686"]
fetched_at: "2026-12-28T09:52:16.528287+00:00"
---

# Auto Captions Skill

## 出来ること

- 動画の音声を文字起こしし、単語ごとのタイミングを保持して字幕を作成します。SRT・VTT・テキスト形式の書き起こしを出力し、字幕の修正、8種類の字幕スタイル、縦横比の変更、翻訳字幕、フォルダ単位の処理に対応するとREADMEに記載されています。

## 目的・背景

- 動画投稿向けの字幕作成と書き出しを、AIエージェントから一連のスクリプトで行うためのスキルです。投稿や予約投稿は任意で、READMEではWoopSocial経由の処理として説明されています。

## 依存関係

- README記載の要件はPython 3.9以降、Pillow、ffmpeg、および文字起こし手段のいずれか（faster-whisper、Apple Silicon上のmlx-whisper、GroqまたはDeepgramのAPIキー、動画既存のSRT/VTT）です。Windowsで予約投稿を使う場合はtzdataも必要と記載されています。

## 実行条件

- Claude Code、Codex、Cursor、OpenClawなど、ローカルでコマンドを実行できるエージェントを想定しています。READMEにはmacOS・Windows・UbuntuでCIを実行するとあります。

対応言語: READMEは字幕翻訳の対象言語として中国語・日本語・韓国語を挙げています。文字起こしの入力言語一覧は確認できません。（出典: https://github.com/social-media-skills/auto-captions-skill）
日本語対応: 日本語は翻訳字幕の対象としてREADMEに記載。音声認識の日本語入力対応はREADMEの提示範囲では不明です。（出典: https://github.com/social-media-skills/auto-captions-skill）

## 最短手順

- READMEの導入例は `npx skills add social-media-skills/auto-captions-skill` です。ジョブJSONを用意し、`scripts/transcribe.py`、`scripts/fix.py`、`scripts/captions.py`、`scripts/styles.py`、`scripts/render.py` の順に実行して、文字起こし・修正・字幕ファイル作成・プレビュー・動画書き出しを行います。翻訳する場合は生成された翻訳テンプレートを埋める手順も記載されています。

## 変更履歴

- 2026-12-28: 初回登録

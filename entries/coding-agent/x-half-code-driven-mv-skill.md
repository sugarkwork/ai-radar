---
name: "code-driven-mv-skill"
genre: "coding-agent"
url: "https://github.com/x-half/code-driven-mv-skill"
repo: "x-half/code-driven-mv-skill"
license: "unknown"
stars: 67
language: "Python"
created: "2026-11-26"
updated: "2026-12-09"
forks: 4
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 8
size_kb: 111
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・品質説明は作者の記載で、独立した動作確認は未実施です。READMEにライセンスの記載がなく、利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2137064181463486838"]
fetched_at: "2026-12-27T19:28:17.723361+00:00"
---

# code-driven-mv-skill

## 出来ること

- READMEによると、音声ファイル（MP3/WAV）と任意のLRC歌詞からMVを制作するためのAgent Skillです。音声のBPM・拍点・エネルギー解析、歌詞のタイミング調整、分鏡の初期化とlint、JavaScriptの時間関数によるフレーム描画、抽帧確認、並列レンダリング、黒フレーム・静止区間・響度などの自動確認を含むと説明されています。これらの機能・品質説明は作者の記載です。

## 目的・背景

- READMEでは、文生動画のランダム性に頼らず、MV.renderFrame(t)で時間を指定してフレームを描くコード駆動方式を掲げています。作者は、音楽の拍や歌詞に合わせた映像制作を目的として説明しています。

## 依存関係

- READMEに明記された構成要素は、Chromium、FFmpeg、Pythonスクリプト、および音声解析・歌詞処理用スクリプトです。faster-whisper、RoFormer、All-In-Oneは該当する任意機能として記載されています。個別のバージョンや全依存関係はREADME抜粋から確認できません。

## 実行条件

- READMEには、MP3またはWAVの楽曲を入力し、任意でLRC歌詞を用意して、リポジトリ全体をAgentのスキルディレクトリへ置くかSKILL.mdを渡す手順があります。OS、必要なPython・Node.js・Chromium・FFmpegのバージョンや追加設定はREADME抜粋に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `code-driven-mv-skill/`全体をAgentのスキルディレクトリに置く（または`SKILL.md`をAgentに渡す）。`song.mp3`または`song.wav`と任意の`song.lrc`を用意し、「按 `code-driven-mv` 这个 skill，为这首歌做一支完整的 MV.」のように依頼します。READMEによると、画風・キャラクター・分鏡・前奏とサビの試片の4段階で利用者の判断を待つ設計です。

## 変更履歴

- 2026-12-27: 初回登録

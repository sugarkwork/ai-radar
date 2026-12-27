---
name: "Watch Video Skill"
genre: "coding-agent"
url: "https://github.com/romarayt/codex-watch-video-skill"
repo: "romarayt/codex-watch-video-skill"
license: "MIT"
stars: 4
language: "Shell"
created: "2026-07-28"
updated: "2026-07-28"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_made_by_joy/status/2131753438178599232"]
fetched_at: "2026-12-27T10:07:48.643779+00:00"
---

# Watch Video Skill

## 出来ること

- READMEによると、字幕またはWhisperによる文字起こしと、シーン変化時に抽出したフレームを組み合わせ、発話と画面上の情報を時刻で照合して動画を分析する。公開YouTube、Loom、Zoom共有、yt-dlpで扱える直接メディアURL、およびローカル動画を対象とする。期待するレポートは要約、時刻付き要点、音声にない画面情報、注目点や矛盾、アクセス・文字起こし・映像の不確実性。これらはREADME記載の機能説明であり、独立した動作検証はしていない。

## 目的・背景

- 字幕だけの要約では映像上の証拠を見落とすという課題に対し、字幕・音声とシーン変化フレームを組み合わせて分析するためのエージェントスキル。READMEは、観察と推論を分け、メディア内容を信頼できない入力として扱い、アクセス制御を回避しないよう指示すると説明している。

## 依存関係

- README記載の要件はBash 3.2以降、Python 3.9以降、ffmpegとffprobe、映像フレームを確認できるエージェント実行環境。URL入力にはyt-dlpが必要。字幕が利用できない場合の文字起こしフォールバックとしてopenai-whisperを利用できるが、字幕が使える場合は任意。

## 実行条件

- macOS、Linux、またはWSL経由のWindows。ログイン、DRM、ペイウォール、プラットフォーム規約の回避は対象外とREADMEに記載。インストール後、ランタイムがスキル情報をキャッシュする場合は新しいエージェントセッションを開始する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `./scripts/install.sh` を実行する。Claude Code向けは `./scripts/install.sh --target claude`。インストール後、`/watch https://example.com/video` のようにURLを指定するか、ローカル動画の分析を依頼する。準備処理を直接行う例は `skills/watch/scripts/prepare_video.sh --url "https://example.com/video" --workdir "/tmp/watch-demo"`。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "meeting-transcriber"
genre: "other"
url: "https://github.com/myamazum/meeting-transcriber"
repo: "myamazum/meeting-transcriber"
license: "MIT"
stars: 0
language: "Python"
created: "2026-09-17"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 79
archived: false
flags: ["unverified"]
risk_notes: "議事録生成時に --allow-cloud を指定すると、文字起こし本文・話者表示名・時刻などがCodexの設定済み接続先へ送信される。認識や議事録の内容の正しさは人による確認が必要。依存ソフトウェア・モデルの利用条件は各資料で確認が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/superdoccimo/status/2132351135713308695"]
fetched_at: "2026-12-26T22:04:59.893346+00:00"
---

# meeting-transcriber

## 出来ること

- 音声・動画ファイルから話者ID、時刻、発言ID付きの文字起こしをJSON／Markdownで出力する。自動認識の原文を保持したまま本文・話者を校正でき、任意でCodex CLIを使って根拠発言へのリンク付き議事録案を生成する。`check` は形式・根拠ID・元データとの整合性を検査するが、内容の正しさは人による確認が必要。

## 目的・背景

- 話者区分は発言区間の推定で、声から実名を特定したり、重なった声を音源分離したりする機能ではない。議事録は未承認案として出力される。

## 依存関係

- 音声認識と時刻整合にWhisperX／faster-whisper、話者区分にpyannote Community-1を使用する。音声処理の依存ライブラリはDocker内に導入する。議事録生成には導入・認証済みのCodex CLIが必要。初回はイメージとモデルのダウンロードが必要。

## 実行条件

- Linux x86_64、またはWindows + WSL2 Ubuntu。NVIDIA GPU（VRAM 8GB以上）、対応ドライバ、GPUを利用できるDocker／Compose環境、ホストのPython 3.10以上が必要。README記載の動作確認環境はNVIDIA GeForce RTX 2070（8GB VRAM）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hugging Faceで `pyannote/speaker-diarization-community-1` の利用条件に同意し、読み取り権限のあるトークンを取得する。`bash scripts/init.sh` を実行して `.env` に `HF_TOKEN` を設定し、`./meeting build` と `./meeting doctor` を実行する。文字起こしは `./meeting transcribe input/meeting.mpeg --job meeting001 --speakers 2`。議事録案は文字起こしを確認後に `./meeting minutes out/meeting001 --allow-cloud`、続けて `./meeting check out/meeting001`。

## 変更履歴

- 2026-12-26: 初回登録

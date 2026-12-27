---
name: "video-understanding-skill"
genre: "coding-agent"
url: "https://github.com/subh05sus/video-understanding-skill"
repo: "subh05sus/video-understanding-skill"
license: "MIT"
stars: 5
language: "Python"
created: "2026-10-20"
updated: "2026-10-25"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 181
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された分析機能・処理時間・精度は作者の説明で、独立した実用性や再現性は未確認。Windows/Linuxでは画面文字認識にTesseract等が必要とされ、顔・姿勢分析はmacOSが必要と記載されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_made_by_joy/status/2131753438178599232"]
fetched_at: "2026-12-27T10:06:51.126763+00:00"
---

# video-understanding-skill

## 出来ること

- 動画ファイルやYouTube等のリンクについて、Claude Codeから要約、チャプター作成、発話・画面内テキストの検索、画面上の文字やカット・音・動きの分析を依頼できるとREADMEは説明している。deep/maxでは編集、モーション、テキスト、デザイン、話し方、音の分析結果を含む共有用ページ、style.json、アニメーションコードを出力すると記載。各回答に根拠となる時刻や画像を付けるという説明もある。これらはREADMEの機能説明で、独立検証は未確認。

## 目的・背景

- READMEは、動画を直接扱えないClaude Codeに動画のフレーム、音声、画面内テキスト等を参照させ、時刻付きの根拠をもとに質問回答や編集スタイル分析を支援する用途として紹介している。

## 依存関係

- READMEのmacOSクイックスタートではHomebrew経由でffmpeg、whisper-cpp、yt-dlpを導入し、画面文字認識用にXcode Command Line Toolsを使う。初回の音声文字起こしでは約470 MBの音声モデルをダウンロードすると記載。画面文字認識はmacOS以外でTesseractを使い、顔・姿勢分析はmacOSが必要との説明がある。

## 実行条件

- READMEではClaude Codeでの利用を案内し、動画処理はffmpegが動く環境で利用可能と説明。macOSの導入例としてHomebrewを示す。Windows/Linuxでは画面文字認識にTesseract等を使う旨があり、顔・姿勢分析はmacOSが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSではHomebrewで `ffmpeg whisper-cpp yt-dlp` を導入し、必要なら `xcode-select --install` を実行する。Claude Codeで `/plugin marketplace add subh05sus/video-understanding-skill`、続けて `/plugin install video-understanding@video-understanding` を実行し、`/watch <動画ファイルまたはリンク> [質問]` で利用する。READMEにはリポジトリをcloneしてスキルとコマンドをsymlinkする方法も記載されている。

## 変更履歴

- 2026-12-27: 初回登録

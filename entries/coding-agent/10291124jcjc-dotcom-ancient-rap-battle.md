---
name: "古人说唱 Battle · ancient-rap-battle"
genre: "coding-agent"
url: "https://github.com/10291124jcjc-dotcom/ancient-rap-battle"
repo: "10291124jcjc-dotcom/ancient-rap-battle"
license: "MIT"
stars: 251
language: "Python"
created: "2026-10-13"
updated: "2026-10-17"
forks: 49
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 25013
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/Ryrenz/status/2120457770914697624"]
fetched_at: "2026-12-02T12:19:23.153085+00:00"
---

# 古人说唱 Battle · ancient-rap-battle

## 出来ること

- Claude Code Skillを使い、歴史上の人物2人のラップ対決動画を制作する。READMEによると、歌詞案と史料注釈、音源・画像生成用の指示、音声処理、動画素材の生成・口パク調整、編集、字幕や注釈、サムネイルと投稿文の作成を支援する。Suno、Midjourney、即梦 Seedanceの操作には利用者の作業が含まれる。

## 目的・背景

- 「曹操 vs 刘备」のような題材から、史料注釈付きの歌詞を作り、短い対決動画にまとめるための手順とスクリプトを提供する。READMEは、史料注釈がAI生成のため、公開前に原文で確認するよう案内している。

## 依存関係

- Claude Code、Sunoアカウント、Midjourneyアカウント、Seedance 2.5を使う即梦会員が必要。MiniMax H3 API KeyはH3ルートで任意。Python 3.9以降、rubberband対応のffmpeg、およびdemucs、faster-whisper、pypinyin、soundfile、scipy、numpy、pillowが必要。READMEは初回に約2GBのモデルをダウンロードすると説明している。

## 実行条件

- README記載の環境はPython 3.9以降とrubberband対応ffmpeg。依存パッケージは `pip install demucs faster-whisper pypinyin soundfile scipy numpy pillow` で導入する。Claude CodeのSkillディレクトリにリポジトリをcloneし、Claude Codeで「做一期 岳飞 vs 秦桧」のように依頼して開始する。動画生成や音源・画像サービスの利用には各サービスのアカウント等が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従ってリポジトリを `~/.claude/skills/ancient-rap-battle`（Windowsでは `%USERPROFILE%\.claude\skills\ancient-rap-battle`）へcloneし、Python依存関係とffmpegを用意する。Claude Codeで題材を指定し、環境チェック後の案内に従って歌詞・音源・画像・動画素材の準備と編集を進める。公開前に史料注釈を原文で確認し、AI生成内容を表示する。

## 変更履歴

- 2026-12-04: 初回登録

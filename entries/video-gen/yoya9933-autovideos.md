---
name: "VideoTurn"
genre: "video-gen"
url: "https://github.com/yoya9933/autovideos"
flags: ["unverified"]
risk_notes: "READMEによると可搬Python・FFmpeg・ImageMagickは版管理対象外。入手方法は添付READMEでは確認できない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "yoya9933/autovideos"
stars: 1
forks: 0
open_issues: 0
size_kb: 2553
language: "Python"
created: "2026-06-08"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:46:56.330050+00:00"
---

# VideoTurn

## 出来ること

- READMEでは、複数のニュースRSSから選題・重複排除を行い、LLMで繁体字中国語の台本を生成し、TTS・字幕・素材を組み合わせて9:16の動画を作る構成を説明している。YouTube Shorts、Instagram Reels、Facebook Reelsへの公開処理と、失敗時の再投稿用状態ファイルも記載されている。

## 目的・背景

- ニュースをテーマ別に短動画へ加工し、公開状況と日次レポートを管理するためのWindows向け構成。READMEの1日24本は目標値。

## 依存関係

- MoneyPrinterTurbo、Python 3.11、MoviePy 2.1.2、FFmpeg、ImageMagick、FastAPIを利用する構成。READMEではEdge TTS / Azure、LLM API、Pexels / Pixabayまたはローカル素材を挙げている。公開先に応じて認証設定が必要。

## 実行条件

- Windows向け可搬環境を前提とする。config.tomlに必要なAPIキーなどを設定する。Instagram Reelsでは公開アクセス可能な動画URLが必要。公開前の確認には --no-upload を利用できる。

対応言語: 旁白台本は繁体字中国語。配音設定例には台湾中国語と中国本土の中国語の音声名がある。（出典: https://github.com/yoya9933/autovideos）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEに従い必要な可搬環境を用意し、config.example.tomlから生成されるconfig.tomlに必要な設定を記入する。
2. リポジトリ直下で `.\run_daily_auto_publish.bat --dry-run` を実行し、選題とpromptの記録を確認する。
3. 動画を確認する場合は `.\run_daily_auto_publish.bat --no-upload` を実行する。

## 変更履歴

- 2026-12-22: 初回登録

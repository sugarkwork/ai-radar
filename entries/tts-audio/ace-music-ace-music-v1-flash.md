---
name: "ACE Music V1 Flash"
genre: "tts-audio"
url: "https://github.com/ACE-Music/ACE-Music-V1-Flash"
repo: "ACE-Music/ACE-Music-V1-Flash"
license: "Apache-2.0"
stars: 738
language: "Python"
created: "2026-12-11"
updated: "2026-12-12"
forks: 47
open_issues: 15
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 4829
archived: false
flags: ["unverified"]
risk_notes: "READMEはApple silicon/Linux x86-64向けシェル導入、Windows向けPowerShell導入を案内している。8 GB GPUメモリ等のハードウェア条件やベンチマーク結果はREADMEの記述であり、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/acemusicAI/status/2131437607804391816"]
fetched_at: "2026-12-12T11:34:55.667915+00:00"
---

# ACE Music V1 Flash

## 出来ること

- READMEでは、テキストの説明と任意の歌詞から、最大10分・48 kHzステレオの歌唱曲またはインストゥルメンタルを生成すると説明している。30言語での歌唱、ABC記譜による旋律・コードの編集、既存曲のカバーにも対応するとしている。これらの機能説明と品質・速度の評価はプロジェクト側の記述。

## 目的・背景

- ACE Music v1 Flashは、ACE Music v1をローカル推論向けに訓練した版として紹介されている。READMEによるとQwen3.5 2Bを基盤にしたループ型Transformerで、デスクトップアプリ、Web画面、CLI、HTTP API付きサービス、agent skillを提供する。

## 依存関係

- READMEのターミナル導入手順はプログラム、Python環境、GPU向けモデルをまとめてインストールすると説明している。詳細な依存関係はこのREADME抜粋だけでは確認できない。

## 実行条件

- READMEはApple silicon、Linux x86-64、Windows向けインストーラーおよび導入コマンドを案内し、GPUメモリ8 GBから利用可能としている。ディスク容量は約13 GBとインストールガイドへの案内に記載。対応するバックエンドや機器別条件の詳細はインストールガイド参照。

対応言語: 歌唱出力はREADMEで30言語に対応すると説明されるが、言語名の一覧は提示されたREADME抜粋では確認できない。（出典: https://github.com/ACE-Music/ACE-Music-V1-Flash）
日本語対応: 歌唱出力の対応言語は30言語とされるが、提示されたREADME抜粋では日本語が含まれるか確認できない。README自体には日本語版へのリンクがあるが、それだけでは歌唱出力の日本語対応を示さない。（出典: https://github.com/ACE-Music/ACE-Music-V1-Flash）

## 最短手順

- READMEの案内に従い、macOS (Apple silicon)/Linux (x86-64)では `curl -fsSL https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.sh | sh`、Windowsでは `irm https://github.com/ACE-Music/ACE-Music-V1-Flash/releases/latest/download/install.ps1 | iex` を実行する。生成例は `acemusic run --example 009 -o duet.flac` または `acemusic run "your description of the song" --lyrics-file lyrics.txt -o song.flac`。READMEの手順を記載したもので、動作は独立検証していない。

## 変更履歴

- 2026-12-12: 初回登録

---
name: "LocAvatar"
genre: "video-gen"
url: "https://github.com/locraftapp/locavatar"
repo: "locraftapp/locavatar"
license: "unknown"
stars: 198
language: "C++"
created: "2026-12-09"
updated: "2026-12-14"
forks: 41
open_issues: 0
commits_30d: 62
commit_cadence: "daily"
commits_90d: 62
size_kb: 18491
archived: false
flags: ["unverified"]
risk_notes: "READMEが示す対応環境はLinux（CUDA）。投稿にあるWindows統合パッケージはこのリポジトリの手順として確認できない。利用条件を含むライセンスの詳細は添付READMEから確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/BaiZhongzh20198/status/2132083862905995706"]
fetched_at: "2026-12-14T01:41:08.521054+00:00"
---

# LocAvatar

## 出来ること

- LocAvatarはVidu S3を含むリアルタイム対話型アバターのローカル実行を目指すプロジェクト。READMEは、画像・音声を入力にした動画生成、音声認識、音声合成などを単一のNVIDIA GPU上で実行できると説明している。性能値はプロジェクト記載のベンチマークで、独立した実測ではない。

## 目的・背景

- READMEは、動画の長さに応じたクラウド利用を避け、ローカルGPU上で対話型アバターを動かす構成として紹介している。

## 依存関係

- READMEのクイックスタートではPython仮想環境、PyTorch 2.8.0（CUDA 12.8用）、CMake、Ninja、およびCUDA関連ライブラリを使う。モデル一式はHugging Face CLIで取得する手順が記載されている。

## 実行条件

- READMEは対象プラットフォームをLinux（CUDA）と記載。ビルド例はRTX 4090向けにCUDAアーキテクチャ89、RTX 5090向けに120を指定する。添付READMEではWindows対応を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のVidu S3手順は、(1) Hugging Face CLIで`locraftapp/vidu-s3-avatar-mini-int4`を取得、(2) Python仮想環境を作成しPyTorch 2.8.0をCUDA 12.8用インデックスから導入、(3) CMakeでビルド設定して`vidu_generate`等をビルド、(4) `vidu_generate`にモデル、人物画像、音声、プロンプト、長さなどを指定して実行する、という流れ。READMEに記載された具体的なコマンドは途中までの抜粋のため、実行例の全引数は確認できない。

## 変更履歴

- 2026-12-14: 初回登録

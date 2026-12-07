---
name: "MOKI Library for DSH"
genre: "coding-agent"
url: "https://github.com/JKZeng-cell/moki-library-for-dsh"
repo: "JKZeng-cell/moki-library-for-dsh"
flags: ["unverified"]
risk_notes: "READMEではWindows上のDSH Desktop 0.2.2-rc.1でテスト済み、互換範囲は>=0.2.2-rc.1 <0.3.0とされている。他のOSやデスクトップ版は追加確認が必要。投稿にある全形式のプレビュー等の詳細はREADME本文だけではすべて確認できない。"
stars: 35
forks: 1
open_issues: 0
size_kb: 20767
language: "JavaScript"
created: "2026-11-11"
updated: "2026-11-15"
archived: false
license: "MIT"
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/NFT_Chen/status/2120843589685240283"]
fetched_at: "2026-12-07T01:39:28.937502+00:00"
---

# MOKI Library for DSH

## 出来ること

- 公式READMEによると、ローカルファイル・フォルダ・リンクの整理、複数形式のプレビュー、Word・Excel・PowerPointの草稿編集、選択箇所をDSHの会話に渡す機能を提供する。対応形式や一部機能には変換要件・制限がある。

## 目的・背景

- DSHの会話と同じ作業場所でファイルを整理、閲覧、選択、編集、保存するためのコミュニティプラグイン。

## 依存関係

- Node.js 22.19以上が必要。ネイティブプレビューウィンドウにはローカルにインストールされたEdgeまたはChromeを使う。FFmpegは追加の音声・動画デコード用の任意依存。

## 実行条件

- README記載のテスト環境はWindowsとDSH Desktop 0.2.2-rc.1。宣言された互換範囲はDSH >=0.2.2-rc.1 <0.3.0。他のデスクトップ版およびOSは追加確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、DSH Desktopのプロファイルを初期化して終了し、リリースのdsh-moki-library-0.1.74.tgzを取得する。DSH CLIで `dsh plugin --profile desktop add "dsh-moki-library@file:<絶対パス>" --allow-build=sharp` を実行し、`dsh plugin --profile desktop list dsh-moki-library --depth 0` で版を確認してからDSHを再起動する。READMEにはDSHの会話へ貼り付けてインストールを依頼する方法も記載されている。これらは資料上の手順であり、ここでは実行・動作確認していない。

## 変更履歴

- 2026-12-07: 初回登録

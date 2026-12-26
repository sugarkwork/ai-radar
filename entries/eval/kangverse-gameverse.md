---
name: "GameVerse"
genre: "eval"
url: "https://github.com/kangverse/GameVerse"
repo: "kangverse/GameVerse"
license: "unknown"
stars: 19
language: "JavaScript"
created: "2026-05-07"
updated: "2026-11-05"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 36
size_kb: 295367
archived: false
flags: ["unverified"]
risk_notes: "一部の2分クリップではキャプションが全区間を覆わず、作者が再注釈・検証中と記載。最終版の選定ではポーズファイルが5件欠落したとの監査報告があり、利用時に個別確認が必要。出典: README。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132468153175146603"]
fetched_at: "2026-12-26T17:02:28.489186+00:00"
---

# GameVerse

## 出来ること

- 連続ゲームプレイ映像、カメラ軌跡、シーン内容・活動の構造化記述を含むデータセット。最終選定版は69,678クリップ、1,655.05時間、349,628,223フレーム。40,752本が約2分で、合計1,358.43時間（全体の82.1%）。Hugging Face配布には各クリップのCSV、カメラ姿勢・キャプションのアーカイブが含まれるが、MP4は含まれず、元動画URLと範囲が提供される。

## 目的・背景

- 長時間のインタラクティブなワールドモデリング研究向けに、短いゲームプレイ断片では見えにくい連続した環境変化を扱うことを目的とする。

## 依存関係

- READMEにはリポジトリのdata_toolsとして、動画を明示的な開始時刻と長さで切り出すツール、およびキャプション区間の被覆状況を測るツールが記載されている。依存パッケージはREADME本文では確認できない。

## 実行条件

- データセット利用に必要なOS、実行環境、依存バージョンはREADME本文では確認できない。元動画の再構成では動画ソースを取得または読み込む必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Hugging FaceのデータセットからCSVと必要な注釈アーカイブを取得し、CSVのpose_path/caption_pathで対応ファイルを参照する。MP4は配布されないため、必要ならCSVのURLと明示された開始時刻・長さを使って元動画から再構成する。clip_idの数値部分だけから正確な時刻を推定しない。

## 変更履歴

- 2026-12-26: 初回登録

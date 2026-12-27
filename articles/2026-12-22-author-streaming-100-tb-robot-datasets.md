---
name: "Streaming 100 TB+ Robot Datasets"
genre: "article"
url: "https://huggingface.co/blog/lerobot/streaming-dataloader"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "性能値は記事の著者による特定構成での測定報告で、独立再測定は未確認。記事はサンプリング方法が全データの均一な混合を保証しないこと、学習中にデータセットを変更しないことを説明している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/OLDPANN/status/2136850206994153723"]
fetched_at: "2026-12-27T04:35:43.046828+00:00"
---

# Streaming 100 TB+ Robot Datasets

## テーマ

- LeRobotで大規模ロボットデータセットを全体ダウンロードせずに学習時ストリーミングする仕組み。

## 著者の主張

- 記事では、選択したエピソードのParquet行と動画バイト範囲を取得し、圧縮動画をメモリ内で再利用する設計を説明。初回に検証済み動画インデックスを用意し、読み取り専用メモリマップで学習プロセス間共有する。著者はRealOmni約10.7 TBを用いた4×H100・8時間の学習で、100万超サンプル、ノード当たり平均42.5サンプル/秒、step時間のデータ待ち0.52%と報告。また8 vCPUの測定では、4ワーカー時にSO-101が607 samples/s（1ワーカー時283）、R3が1,130–1,354 samples/sだったと報告。

## 裏取り・注意点

- 記事に記載された開始手順は `lerobot-train` に `--dataset.streaming=true` を追加する。Bucketの場合は `--dataset.repo_id=<owner>/<bucket>` と `--dataset.repo_type=bucket` を指定し、round-robinを試す場合は `--dataset.streaming_sampling_strategy=round_robin` を追加する。機能は記事執筆時点でLeRobotの `main` ブランチ向けと記載。性能値は著者の報告であり、独立再現は未確認。記事はサンプリングが全データの均一な混合を意味しないこと、データセットの変更でインデックス整合性が崩れ得るため学習中はソースを変更しないことも説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Hugging Face公式ブログ記事](https://huggingface.co/blog/lerobot/streaming-dataloader)

## 変更履歴

- 2026-12-27: 初回登録

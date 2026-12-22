---
name: "NoTensorStrata"
genre: "model-serving"
url: "https://github.com/fgroo/NoTensorStrata"
flags: ["unverified"]
risk_notes: "性能値と検証結果は作者の報告。動画の時系列処理の詳細やメモリ予約の具体的な仕組みは添付READMEだけでは確認できない。"
repo: "fgroo/NoTensorStrata"
stars: 25
forks: 1
open_issues: 2
size_kb: 55139
language: "C++"
created: "2026-11-30"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134531001795666231"]
fetched_at: "2026-12-21T08:07:48.592353+00:00"
---

# NoTensorStrata

## 出来ること

- Qwen4-35B-A3B、Qwen3.8-Flash-Next、Inkling-2-Miniのセットアップと配信を提供。READMEでは画像・動画入力、NVFP4 KVキャッシュ、DFlash2による投機的デコードを説明している。

## 目的・背景

- Strataのフォーク。コンシューマー向けAMD RDNA2での推論を対象に、量子化カーネルとGPU・ホストメモリの利用設定を調整している。作者はRX 6800 16 GB環境でベンチマーク結果を報告している。

## 依存関係

- READMEではROCm/HIPとTheRock 10.4.0のランタイム構成を説明。必要パッケージは setup.sh --check で確認できる。セットアップ時には固定されたHugging Faceのコミットからモデルを取得する手順がある。

## 実行条件

- READMEの測定環境はRX 6800 16 GB、Ryzen 7 5800X3D、64 GB DDR4。RDNA1/2向けランタイムの対象として gfx1010..1012、gfx1030..1032 を記載。ディスクリートGPUで32Kを超えるコンテキストを使う場合、RAM KVストリーミングを推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで ./setup.sh --check を実行し、依存パッケージを確認する。notstrata setup q40 -i で対話設定を行い、notstrata q40 で配信する。更新後は notstrata migrate --check で設定移行を確認できる。

## 変更履歴

- 2026-12-22: 初回登録

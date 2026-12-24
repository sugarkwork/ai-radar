---
name: "edama-petit-0.1-31b-a3b-roleplay-ja-ternary"
genre: "other"
url: "https://huggingface.co/StudioYebisu-ship-it/edama-petit-0.1-31b-a3b-roleplay-ja-ternary"
model: "StudioYebisu-ship-it/edama-petit-0.1-31b-a3b-roleplay-ja-ternary"
license: "apache-2.0"
downloads: 316
likes: 2
created: "2026-12-22"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "対象モデルページを直接取得できず、必要VRAM・対応ランタイム・対象モデル固有の推論手順は確認できていない。投稿の「VRAM 5.1GiB / T4対応」は対象モデルの条件として一次資料で確認できず、関連ページではT4対応はW4A8版、対象の3値化版は23/23 MoE GPU常駐として区別されている。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/studio_yebisu/status/2135915449498137010"]
fetched_at: "2026-12-24T17:33:38Z"
---

# edama-petit-0.1-31b-a3b-roleplay-ja-ternary

## 出来ること

- 日本語キャラクターロールプレイ向けモデルの厳密3値化版として配布されている。配布者の関連ページによると、重みは3シャード・12.20 GiBで、値は{-1, 0, +1}、推論時は23/23のMoEエキスパートをGPUに常駐させる構成。

## 目的・背景

- 配布者は、ベースモデルを日本語キャラクターロールプレイ向けに調整したモデル群の低容量形式として位置付けている。ベースは31.2B総パラメータ、約3.2BアクティブのHybrid Mamba-2／Attention MoEと説明されている。

## 収録ファイル

- 配布者の関連ページに記載された対象リポジトリの構成は、厳密3値化モデルの3シャード（合計12.20 GiB）。対象ページ自体のファイル一覧は取得できていない。

## 実行条件

- 必要VRAM、対応ソフトウェア、実行環境の条件は対象ページから確認できていない。投稿文のVRAM 5.1 GiB／T4対応は一次資料で対象モデルの条件として確認できず、配布者の関連ページではT4対応は別のW4A8版に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象モデル固有の実行手順は確認できていない。配布者の関連ページは専用推論アプリEdama Studioを案内しているが、対象モデルの利用条件・手順として同一視できる記述は確認できなかった。

## 変更履歴

- 2026-12-24: 初回登録

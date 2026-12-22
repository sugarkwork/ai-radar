---
name: "OpenVLA"
genre: "other"
url: "https://github.com/openvla/openvla"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は独立検証していない。READMEの推論例にはカメラ取得とロボット制御の仮実装が含まれる。事前学習モデルには基盤モデル由来のライセンス制約がある。"
repo: "openvla/openvla"
stars: 7433
forks: 890
open_issues: 124
size_kb: 259
language: "Python"
created: "2024-06-13"
updated: "2025-03-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134939431257907383"]
fetched_at: "2026-12-21T13:29:37.422757+00:00"
---

# OpenVLA

## 出来ること

- READMEによれば、画像と言語指示からロボットの行動を予測し、RLDS形式のデータで学習できる。全体・部分・LoRA微調整とREST APIによる提供の例がある。

## 目的・背景

- 汎用ロボット操作のためのVision-Language-Actionモデルの学習・微調整を目的とする。

## 依存関係

- 推論例はtorch、transformers、timm、tokenizers、Pillowを使用。学習環境ではPyTorch 2.2系、FlashAttention 2などを指定。コードはMITライセンス。

## 実行条件

- READMEはPython 3.10で構築し、3.8以上との互換性を想定。推論例はCUDA GPUを使用する。FlashAttention 2は推論例では任意。事前学習モデルの利用には基盤モデルのライセンス条件が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGetting Startedに従いrequirements-min.txtの依存関係を導入する。AutoProcessorとAutoModelForVision2Seqでopenvla/openvla-7bを読み込み、画像と指示をprocessorに渡し、predict_actionで行動を予測する。実機との接続部分は別途実装が必要。

## 変更履歴

- 2026-12-22: 初回登録

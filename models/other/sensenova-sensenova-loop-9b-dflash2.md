---
name: "SenseNova-Loop-9B-DFlash2"
genre: "other"
url: "https://huggingface.co/sensenova/SenseNova-Loop-9B-DFlash2"
model: "sensenova/SenseNova-Loop-9B-DFlash2"
license: "apache-2.0"
downloads: 2719
likes: 10
created: "2026-11-20"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "速度値は配布者が4基のNVIDIA H800で固定プロンプト3,030件を使い、各条件1回測定した報告。独立した再測定ではなく、他の環境での実用性や再現性は未確認。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125500559805362685"]
fetched_at: "2026-12-28T18:16:33Z"
---

# SenseNova-Loop-9B-DFlash2

## 出来ること

- SenseNova-Loop-9Bの推論時に候補トークンを並列生成し、対象モデルが検証するドラフトモデル。モデルカード記載の測定では、4基のNVIDIA H800環境で対象モデル単体に対し約1.34〜2.14倍のスループットが報告されている。

## 目的・背景

- SenseNova-Loop-9Bの生成を投機的デコードで高速化するためのドラフトチェックポイント。対象モデルと一緒にデプロイする設計で、対象モデル内蔵のMTP重みとは別に読み込む。

## 収録ファイル

- BF16、967Mパラメータ、5デコーダ層のチェックポイント。

## 実行条件

- モデルカードの評価環境はPython 3.10.20、PyTorch 2.11.0+cu130、Triton 3.6.0、Transformers 5.8.0。掲載の起動スクリプトは4基のGPUでテンソル並列を使う。LightLLM統合を利用する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順に従い、LightLLMの統合ブランチを取得し、対象モデルと本ドラフトモデルをそれぞれダウンロードして、`test/start_scripts/sensenova_loop/sensenova_loop_dflash2.sh`を起動する。既定のドラフト長は検証ラウンドごとに5トークン。`MTP_STEP=7`で7トークンに変更できる。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Ready-Art/tabbyAPI-Fork"
genre: "model-serving"
url: "https://github.com/Ready-Art/tabbyAPI-Fork"
repo: "Ready-Art/tabbyAPI-Fork"
license: "AGPL-3.0"
stars: 1
language: "Python"
created: "2026-11-19"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4751
archived: false
flags: ["unverified"]
risk_notes: "README添付は uv のセットアップ手順途中で切れており、以降の手順は確認できません。README記載の機能・対応状況・実機検証の記述はリポジトリ作者の説明で、独立検証ではありません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125576721382436869"]
fetched_at: "2026-12-28T21:40:13.950543+00:00"
---

# Ready-Art/tabbyAPI-Fork

## 出来ること

- FastAPIベースのアプリケーションとして、ExLlamaV2およびExLlamaV3バックエンドを使ったLLMテキスト生成を提供するAPIサーバーです。READMEはReadyArt ExLlamaV2 forkとの組み合わせで、SP/MP tensor parallelism、MTP speculative decoding、TP CUDA graphs、Gemma-4のthinking/tool-call処理などを追加すると説明しています。

## 目的・背景

- READMEは本プロジェクトをExLlamaV2/V3向けの公式APIバックエンドサーバーと説明しています。また、rolling releaseで変更や不具合があり得ること、小規模な趣味プロジェクトで本番サーバー向けではないことを明記しています。

## 依存関係

- ReadyArt ExLlamaV2 forkを使う記載の経路では、Python 3.12、CUDA対応PyTorch、CUDA toolkit（nvccをPATH上に配置）、FlashInfer 0.7.4以上（Linuxで必須）、Flash-Attention 2が必要とREADMEにあります。記載されたテスト構成はPython 3.12.15、torch 2.15.0+cu132、CUDA toolkit 13.5、FlashInfer 0.7.4、flash-attn 2.8.3です。

## 実行条件

- READMEによれば、ReadyArt forkのビルド・テストはSM86（Ampere、RTX 3090）で行われ、Windowsはsingle-GPU inferenceに対応します。READMEは主な最適化経路を4×RTX 3090、PCIe P2P、NCCL_P2P_LEVEL=PXB、各GPU 200 W制限で説明しています。これらはREADMEに記された作者側の条件・報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに掲載された手順冒頭は、uvをインストールし、Python 3.12を導入して仮想環境を作成し、forkをビルドする前にCUDA 13.2対応torchを入れる流れです。添付本文はuvのインストールコマンド付近で途切れており、完了までの手順は確認できません。

## 変更履歴

- 2026-12-28: 初回登録

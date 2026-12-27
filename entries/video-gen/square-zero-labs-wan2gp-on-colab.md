---
name: "Wan2GP on Google Colab"
genre: "video-gen"
url: "https://github.com/Square-Zero-Labs/Wan2GP-on-Colab"
repo: "Square-Zero-Labs/Wan2GP-on-Colab"
license: "Apache-2.0"
stars: 231
language: "Jupyter Notebook"
created: "2025-10-28"
updated: "2026-11-12"
forks: 95
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるWan、Hunyuan Video、LTX、Flux、Qwen Imageの対応範囲は、このリポジトリのREADMEでは確認できない。READMEは無料ColabのT4（通常15 GB VRAM）では多くのWan2GPチェックポイントに不足し、Wan 2.2 TextImage2Video 5B FastWanを480pで使うよう案内している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenghouxuyao/status/2124751727639642390"]
fetched_at: "2026-12-27T09:02:22.689795+00:00"
---

# Wan2GP on Google Colab

## 出来ること

- Google ColabのGPUランタイムにWan2GPをセットアップし、Gradio UIを起動するノートブック。READMEでは、Wan2GPの取得・更新、システムおよびPython依存関係の導入、起動までを自動化すると説明している。

## 目的・背景

- 新しいGPU対応ColabランタイムでWan2GPを利用するためのセットアップ手順をまとめたリポジトリ。README記載の手順・機能であり、独立した動作確認は行われていない。

## 依存関係

- READMEによると、ノートブックがWan2GPのリポジトリとシステム・Python依存関係を導入する。セットアップ中は安定したインターネット接続が必要。

## 実行条件

- GoogleアカウントとColab GPUランタイムへのアクセスが必要。無料枠では通常15 GB VRAMのT4が提供され、多くのWan2GPチェックポイントには不足するとREADMEが説明している。無料枠での案内はWan 2.2 TextImage2Video 5B FastWan、480p。Colabのセッション維持中は最後のセルを実行したままにする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Colabでノートブックを開き、GPUアクセラレータを有効にして上から順にセルを実行する。必要に応じてGoogle Driveへのチェックポイント、LoRA、出力、モデルキャッシュの保存を設定し、最後のセルを動かしたままGradio UIを利用する。

## 変更履歴

- 2026-12-27: 初回登録

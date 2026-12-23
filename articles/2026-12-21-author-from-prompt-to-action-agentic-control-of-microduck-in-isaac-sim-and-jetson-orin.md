---
name: "From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano"
genre: "article"
url: "https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事のデモ結果と機能説明は著者の報告であり、独立した実機・再現性の確認ではない。記事は実物のMicroduckへの接続を次の記事で扱うとしており、この記事の手順はIsaac Sim上のHILデモを対象とする。記事のCosmos 3 Edgeセットアップ記述と、確認時点のリポジトリREADME（JetsonセットアップはVLMを準備せず、Cosmos 3 Edgeは別手順の任意レシピ）には差があるため、VLMの構成はREADMEの現行手順も参照すること。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135334390771151016"]
fetched_at: "2026-12-23T02:09:49.793062+00:00"
---

# From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano

## テーマ

- NVIDIA Isaac SimとJetson Orin Nanoを使い、Microduck向けエージェントをハードウェア・イン・ザ・ループ（HIL）構成で動かすチュートリアル。

## 著者の主張

- 記事は、Linux GPUワークステーションでIsaac SimとNewtonを動かし、Jetson Orin NanoでエージェントとPollenのロボット制御ソフトウェアを実行する構成を説明する。記事記載の手順は、両機に同じMicroduck-with-Jetsonリポジトリ版をチェックアウトし、ワークステーションで `bash scripts/setup_workstation.sh`、Jetsonで `bash scripts/setup_jetson.sh` を実行、続いてワークステーションから `python3 scripts/jetson_hil.py jetson@orin-nano` を起動するもの。記事では、ブラウザーのコンソール操作、チャット指示、シーンのリセット、StopまたはCtrl+Cによる中断も案内している。著者らはシミュレーションで着座・起立・周囲の確認・青いボールへの移動・転がり動作を示したと報告している。

## 裏取り・注意点

- 記事自体が手順の出典であり、記事に記載された公開日は2026-12-21。対象のNVIDIA-AI-IOT/Microduck-with-Jetson READMEも確認した。READMEはUbuntu 24.04 x86-64のRTXワークステーション、Jetson Orin Nano（JetPack 7.2 / L4T R39.2）、Docker・NVIDIA Container Toolkit・ネットワーク接続等を要件としており、セットアップとHIL起動の大枠は記事と一致する。READMEでは `setup_jetson.sh` はVLMをインストール・準備せず、VLM接続は別手順で設定する。Cosmos 3 Edgeは任意の別レシピと記載されているため、記事のCosmos説明と区別する。デモ結果は記事著者の報告で、独立した動作確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（手順・公開日）: https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck
対象リポジトリREADME（要件・セットアップ・ライセンス記載）: https://github.com/NVIDIA-AI-IOT/Microduck-with-Jetson

## 変更履歴

- 2026-12-23: 初回登録

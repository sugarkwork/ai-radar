---
name: "Olares"
genre: "agent-framework"
url: "https://github.com/beclab/Olares"
repo: "beclab/Olares"
license: "AGPL-3.0"
stars: 5442
language: "Go"
created: "2024-04-29"
updated: "2026-12-27"
forks: 342
open_issues: 165
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 657406
archived: false
flags: ["unverified"]
risk_notes: "The X post's reported 24 GB RTX 5090 Laptop setup, e-commerce image workflow, video drafting, music timing, legal-document test results, and cited model/app licensing restrictions are not established by this README. Treat those as the post author's reports; this repository entry does not verify them."
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136852697525682517"]
fetched_at: "2026-12-27T04:49:30.013792+00:00"
---

# Olares

## 出来ること

- READMEによると、Olaresは所有するハードウェア上でAIエージェントとLLMを動かすオープンソースのパーソナルクラウドOS。ローカルAIアプリ・モデルの導入、複数ノードのGPU管理、ファイル・ストレージ管理、プライベートネットワークとアクセス制御などを提供すると説明されています。

## 目的・背景

- READMEは、個人データを第三者のクラウドサービスへ預けず、所有するハードウェアでAIやアプリを利用できるセルフホスト環境としてOlaresを位置付けています。

## 依存関係

- READMEでは、Linux上での導入にUbuntuまたはDebianとsudo権限が必要とされています。インストールスクリプトは公式のolares.shから取得してBashで実行します。

## 実行条件

- 既存Linuxへのスクリプト導入要件として、CPU 4コア以上、利用可能RAM 8 GB以上、SSD空き容量150 GB以上、Ubuntu 22.04〜25.04またはDebian 12/13が記載されています。HDDではインストールに失敗するとREADMEにあります。専用GPUは任意で、ローカルAIの高速化に利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの日本語版が存在する。AIエージェントやLLMの入力・出力における日本語対応範囲はREADMEから確認できない。（出典: https://github.com/beclab/Olares）

## 最短手順

- UbuntuまたはDebianホストでsudo権限のあるアカウントから `curl -fsSL https://olares.sh | bash -` を実行します。セットアップ後、ブラウザーでOlaresデスクトップのアドレスを開きます。READMEは詳細な手順とトラブルシューティングを公式Linuxスクリプト導入ガイドに案内しています。

## 変更履歴

- 2026-12-27: 初回登録

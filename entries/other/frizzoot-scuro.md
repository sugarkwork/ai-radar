---
name: "Scuro"
genre: "other"
url: "https://github.com/frizzoot/Scuro"
repo: "frizzoot/Scuro"
license: "Apache-2.0"
stars: 35
language: "Go"
created: "2026-12-26"
updated: "2026-12-29"
forks: 1
open_issues: 1
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 3358
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・セキュリティ説明は作者による説明で、独立した動作検証は未確認です。READMEでは本リリースをalphaとし、CPU VMはWindows 11/WSL2および64-bit ARM Linuxでexperimentalとしています。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/ai_hakase_/status/2137704406439088299"]
fetched_at: "2026-12-29T01:27:09.632742+00:00"
---

# Scuro

## 出来ること

- READMEによると、ScuroはLinux向けのmicroVM管理エンジンで、CLIとターミナルダッシュボードを備えます。VM管理、ポリシールーター、認証情報管理、暗号化ストレージ、イメージ・カーネル管理、MCPサーバーなどを含むと説明されています。保存したDebian VMの再開、タスク用の一時VM、VM間接続、プロジェクト単位のVM管理、OCIアーカイブや既存ディスクからのインポート手順もREADMEにあります。

## 目的・背景

- READMEは、VM管理・ネットワーク分離・暗号化ストレージ・アクセス制御を一つのシステムにまとめる、Linux向けの軽量でセキュリティ重視のmicroVMエンジンと説明しています。各VMに、リソース・アクセス先・必要な保護を定義するポリシーを設定する設計です。

## 依存関係

- READMEのホスト要件は、ハードウェア仮想化、/dev/kvm、systemd、cgroup v2、nftablesを備えたx86-64 Linuxです。参照ホストはUbuntu 26.04です。ソースビルドでは不足ツールがある場合に必要なパッケージを表示すると記載されています。個別の依存パッケージ一覧はREADME本文にありません。

## 実行条件

- READMEでは、alpha版のパッケージはx86-64 Linuxホスト上のCPU専用Debian VM向けとされています。64-bit ARM Linuxはソースからのインストール、Windows 11/WSL2と64-bit ARM LinuxのCPU VMはexperimentalです。GPUパススルーにはLinux、IOMMU、NVIDIA Turing世代（GTX 16/RTX 20）以降が必要で、AMD/Intel GPUは非対応と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース導入例は、`git clone --branch v0.1.0-alpha.2 --depth 1 https://github.com/frizzoot/Scuro.git`、`cd Scuro`、`sh packaging/install.sh`の順です。インストール後、ホストにSSH鍵を用意して`scuro create -connect Debian`を実行するとDebian VMを作成して接続します。初回起動ではDebianパッケージサーバーへの接続が必要とREADMEにあります。

## 変更履歴

- 2026-12-29: 初回登録

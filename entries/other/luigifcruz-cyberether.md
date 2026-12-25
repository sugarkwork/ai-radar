---
name: "CyberEther"
genre: "other"
url: "https://github.com/luigifcruz/CyberEther"
repo: "luigifcruz/CyberEther"
license: "MIT"
stars: 916
language: "C++"
created: "2021-03-16"
updated: "2026-12-25"
forks: 67
open_issues: 20
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 145803
archived: false
flags: ["unverified"]
risk_notes: "READMEではAPIは安定しておらず変更される可能性があると説明されています。「CyberEther」の名称使用には事前許可が必要です。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123740647098077555"]
fetched_at: "2026-12-25T19:47:35.453642+00:00"
---

# CyberEther

## 出来ること

- GPU加速によるリアルタイム信号の可視化とデータ処理を行うフレームワーク。フローグラフエディターでリアルタイム処理パイプラインを作成・実行でき、Python API「Superluminal」でカスタム信号可視化を作成できます。Web版はWebAssemblyとWebGPUを使い、インストールなしで利用できるとREADMEに記載されています。

## 目的・背景

- 作者 Luigi Cruz が2021年に個人プロジェクトとして作成。READMEは、各プラットフォームで低レベルのグラフィックスAPIを利用し、リアルタイム信号処理と可視化を行うフレームワークと説明しています。

## 依存関係

- グラフィックス対応としてVulkan、Metal、WebGPUを挙げています。Web版はWebAssemblyとWebGPUを利用します。ソースからのビルドに必要な依存関係はREADMEからリンクされたビルドガイドを参照するよう案内されています。

## 実行条件

- READMEではmacOS、Linux、Windows、iOS/iPadOS、Android、Raspberry Pi、ブラウザーで実行可能としています。公式のビルド済み配布はLinux（AppImage、tar.gz）、Windows（MSI）、macOS（PKG）。グラフィックスバックエンドの利用可否は対象デバイスに依存し、CUDA・Vulkan・WebGPU向けcomputeは開発中と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーではREADMEの「Try Online」からWeb版を開きます。デスクトップでは公式Releasesから対象OSのビルド済み配布を選びます。独自ビルドは公式ビルドガイドに従います。

## 変更履歴

- 2026-12-25: 初回登録

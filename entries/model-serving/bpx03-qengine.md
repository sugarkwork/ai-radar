---
name: "QEngine"
genre: "model-serving"
url: "https://github.com/bpx03/QEngine"
repo: "bpx03/QEngine"
license: "MIT"
stars: 403
language: "C++"
created: "2026-10-22"
updated: "2026-12-26"
forks: 56
open_issues: 11
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 18841
archived: false
flags: ["unverified"]
risk_notes: "速度・対応構成はREADMEに記載された作者側の説明・測定値で、独立した再現確認はしていない。READMEでは「Built and tested on one home machine」と記載されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2137034241112199631"]
fetched_at: "2026-12-27T18:06:44.491367+00:00"
---

# QEngine

## 出来ること

- READMEによると、NVIDIA RTX 3000・4000・5000シリーズのGPUを使い、LinuxまたはWindows上で大規模言語モデルを実行できる。OpenAI・Anthropic互換API、ストリーミング、ツール呼び出しなどを説明している。3枚の24 GB GPUを使うモデル例も掲載されている。

## 目的・背景

- ローカルのNVIDIA GPUで大規模言語モデルを動かす推論エンジンとして案内されている。READMEには「Built and tested on one home machine」とある。

## 依存関係

- LinuxのDocker手順ではDockerとNVIDIA Container Toolkitを使用する。ソースビルド手順ではREADMEからビルド要件ページを参照しているが、そのページの内容は今回確認していない。

## 実行条件

- READMEのクイックスタート例は、NVIDIAドライバーとCUDA 13.1以降、RAM 32 GB（64 GB推奨）、空きディスク60 GBを要件としている。LinuxではDocker実行またはソースビルドの手順がある。Windowsはインストーラーによる導入手順がある。モデルごとのGPU・RAM条件は異なるため、READMEの対応モデル表を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxのDocker例では、DockerとNVIDIA Container Toolkitをセットアップし、モデルをダウンロードしてからREADME掲載の`docker run`コマンドでサーバーを起動する。ログに`[server] ready`が出た後、README掲載のcurl例でリクエストする。Windowsではインストーラーを起動し、Modelsページからモデルを取得してChatページを使う。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "assetcraft"
genre: "coding-agent"
url: "https://github.com/exalynt/assetcraft"
repo: "exalynt/assetcraft"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-19"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 79
commit_cadence: "daily"
commits_90d: 79
size_kb: 24628
archived: false
flags: ["unverified"]
risk_notes: "生成品質、所要時間、GPU要件の実環境での再現性は独立検証されていません。READMEは作成にNVIDIA GPU（約16 GB VRAM）、ComfyUI（約67 GBのモデル）、Python 3.11以上、Node.js 24が必要としています。モデルとエフェクトにはリポジトリとは別の利用条件があります。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137020393030389769"]
fetched_at: "2026-12-27T13:34:43.427461+00:00"
---

# assetcraft

## 出来ること

- コーディングエージェントからゲーム用のピクセルアート、アニメーション、エフェクト、UI、音声を作成できます。READMEによると、ブラウザーのcanvasで素材をゲーム内の実寸で並べて確認でき、editorでアニメーションのフレームにエフェクトや音声を配置できます。スプライトシートと、フレーム寸法・時間・ヒットフレーム等を含むJSONを出力します。

## 目的・背景

- 個別素材の見た目だけでなく、ゲーム内での組み合わせやタイミングも確認しながら制作し、既存のゲームプロジェクトで読み込める素材とJSONを用意することを目的としています。READMEは、ローカルGPU上でモデルを動かす構成と説明しています。

## 依存関係

- README記載の制作環境はComfyUIと約67 GBのモデル、NVIDIA GPU（約16 GBのメモリ）、Python 3.11以上（uvまたはpipx）、Node.js 24です。例の閲覧にはGPUやComfyUIは不要とされています。モデルごとにライセンス条件が異なります。

## 実行条件

- READMEの導入例は `uv tool install git+https://github.com/exalynt/assetcraft` の後に `assetcraft install` と `assetcraft status` を実行します。WindowsではWSLを使う手順がgetting startedに案内されています。制作にはNVIDIA GPUとComfyUIのセットアップが必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、uvでGitHubリポジトリからツールをインストールし、`assetcraft install` でエージェント用スキルを導入、`assetcraft status` で不足環境を確認します。その後、エージェントにゲーム用キャラクター等を依頼します。canvasで素材を確認し、editorでフレームにエフェクトや音声を配置して、ゲーム用JSON等を出力します。

## 変更履歴

- 2026-12-27: 初回登録

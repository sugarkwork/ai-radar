---
name: "IP-Adapter"
genre: "image-gen"
url: "https://github.com/tencent-ailab/IP-Adapter"
repo: "tencent-ailab/IP-Adapter"
license: "Apache-2.0"
stars: 6738
language: "Jupyter Notebook"
created: "2023-08-16"
updated: "2024-06-28"
forks: 434
open_issues: 301
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 75624
archived: false
flags: ["unverified"]
risk_notes: "投稿はキャラクターの一貫性維持や漫画ページ制作への利用を述べていますが、READMEで確認できるのは画像プロンプトによる画像生成などです。漫画制作やキャラクター一貫性への効果はREADMEから確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:42:15.404532+00:00"
---

# IP-Adapter

## 出来ること

- 公式READMEでは、事前学習済みのテキスト画像拡散モデルに画像プロンプト機能を加える軽量アダプターとして説明されています。画像バリエーション、画像から画像への生成、インペインティング、画像プロンプトを使った構造的生成やマルチモーダルプロンプト生成のデモが案内されています。

## 目的・背景

- READMEによると、IP-Adapterは画像プロンプトをテキスト画像生成モデルで利用するためのアダプターです。テキストプロンプトと画像プロンプトを組み合わせた生成にも対応すると説明されています。

## 依存関係

- READMEの導入例では diffusers==0.22.1、IP-Adapter本体、Git LFSを使用します。デモ実行用としてStable Diffusion v1.5、VAE、Realistic Vision、ControlNetモデルなどのダウンロード先も案内されています。

## 実行条件

- READMEにはSD 1.5およびSDXL 1.0向けのノートブックが掲載されています。必要なモデルをダウンロードしてノートブックを使う手順が示されています。実行環境のOSや必要な計算資源はREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationに従い、`pip install diffusers==0.22.1` と `pip install git+https://github.com/tencent-ailab/IP-Adapter.git` を実行し、Git LFSを導入してHugging Faceの `h94/IP-Adapter` を取得します。続いてREADMEが列挙するデモ用モデルを用意し、用途に対応するREADME掲載のノートブックを使います。

## 変更履歴

- 2026-12-22: 初回登録

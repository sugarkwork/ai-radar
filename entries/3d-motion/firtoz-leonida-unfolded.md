---
name: "Leonida Unfolded"
genre: "3d-motion"
url: "https://github.com/firtoz/leonida-unfolded"
repo: "firtoz/leonida-unfolded"
license: "GPL-3.0"
language: "TypeScript"
flags: ["unverified"]
risk_notes: "対応するゲーム表示には、利用者が適法に取得したXbox Series版GTA VI v1.0.2.1のゲームファイルが必要。READMEに記載のない版の互換性は不明。投稿で紹介されたシェーダー解説手順がこのリポジトリに含まれるかは未確認。"
stars: 60
forks: 4
open_issues: 3
size_kb: 4020
created: "2026-11-27"
updated: "2026-12-28"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2137881343803506888"]
fetched_at: "2026-12-31T23:23:26.125930+00:00"
---

# Leonida Unfolded

## 出来ること

- ブラウザでゲームマップを表示し、徒歩または自由飛行で探索できる。カメラ位置と向きをブックマークとしてコピーできる。ゲームファイルなしで試せるサンプル島も用意されている。READMEは独立した読み取り専用ツールと説明している。

## 目的・背景

- GTA VIのLeonidaを3Dで探索・学習するためのブラウザビューアー。投稿で触れられている地形シェーダーの解説動画・手順と、このリポジトリの機能はREADME上で確認できる範囲を分けて扱う。

## 依存関係

- ソースから実行する場合はBunが必要。ゲーム表示には対応するゲームファイルが必要で、ブラウザ上でローカルに読み込む。

## 実行条件

- ゲーム表示にはWebGL 2対応のデスクトップブラウザと、利用者が適法に取得したXbox Series版v1.0.2.1の対応ファイルが必要。サンプル島はゲームファイルなしで利用できる。対応GPUではWebGPUを試し、WebGLへ切り替える選択肢もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ゲーム表示はデスクトップブラウザでビューアーを開き、Choose game folderから対応するゲームフォルダーを選ぶ。Pause mapで地域を選び、Explore hereで探索を開始する。サンプルを試す場合は開始画面のTry the sample islandを選ぶ。ソースから起動する場合はBunを用意し、README記載のbun install --frozen-lockfile、bun run devを実行する。

## 変更履歴

- 2027-01-01: 初回登録

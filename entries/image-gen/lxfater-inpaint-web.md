---
name: "Inpaint-web"
genre: "image-gen"
url: "https://github.com/lxfater/inpaint-web"
repo: "lxfater/inpaint-web"
license: "GPL-3.0"
stars: 6143
language: "TypeScript"
created: "2023-11-18"
updated: "2025-12-23"
forks: 711
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 175923
archived: false
flags: ["unverified"]
risk_notes: "投稿の「数秒で補完」「ローカル実行で画像がアップロードされない」および業務上の効果は、READMEの記載からは確認できません。READMEではSegment AnythingとStable Diffusionの統合は未実装のロードマップ項目です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/zhanglin0829/status/2131789682690384133"]
fetched_at: "2026-12-27T07:58:53.643084+00:00"
---

# Inpaint-web

## 出来ること

- WebGPUとWASMを使い、ブラウザー上で画像修復（inpainting）と画像アップスケーリングを行うツールです。READMEでは画像変更履歴、モデル最適化、モデルへの後処理統合、アップスケーリングを完了項目として挙げています。Segment Anythingによる選択・除去とStable Diffusionによる画像置換は未実装のロードマップ項目です。

## 目的・背景

- 無料・オープンソースのブラウザー内画像修復・アップスケーリングツールとしてREADMEで紹介されています。投稿者は製品写真の不要物除去や古い画像の高解像度化などの用途を述べていますが、その処理速度や業務効果はREADMEから確認できません。

## 依存関係

- READMEはWebGPUとWASMを利用すると説明しています。個別の依存パッケージやバージョンはREADMEに記載されていません。

## 実行条件

- README記載の開発手順は、リポジトリで `npm install` を実行し、その後 `npm run start` で起動するものです。必要なNode.jsやブラウザーのバージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを用意し、`npm install` を実行してから `npm run start` を実行します。READMEにはデモページへのリンクもあります。

## 変更履歴

- 2026-12-27: 初回登録

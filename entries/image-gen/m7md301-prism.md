---
name: "PRISM"
genre: "image-gen"
url: "https://github.com/m7md301/PRISM"
flags: ["unverified"]
risk_notes: "投稿はSDXL・FLUX対応とjailbreak必須を述べていますが、添付READMEの確認範囲ではどちらも確認できません。READMEは2.2.13を現行ステータスとしており、2.2.1当時の対応状況はこの資料だけでは確定できません。投稿記載の性能値は独立実測ではありません。"
repo: "m7md301/PRISM"
stars: 2
forks: 0
open_issues: 0
size_kb: 11960
language: "C++"
created: "2026-12-26"
updated: "2027-01-01"
archived: false
license: "GPL-3.0"
commits_30d: 63
commits_90d: 63
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Disha34xc/status/2138880934095286710"]
fetched_at: "2027-01-01T10:28:00.510042+00:00"
---

# PRISM

## 出来ること

- PS5上で動く画像生成スタジオ。stable-diffusion.cppをコンソールGPUで動かし、ブラウザーUI、OpenAI/AUTOMATIC1111互換画像API、モデルダウンローダー、TVダッシュボードを提供するとREADMEに記載されています。READMEはNemotron-Labs-Image-30B-A3Bについて、1024×1024のテキストから画像への生成に対応すると説明しています。

## 目的・背景

- PS5上で画像生成サーバー、Web UI、モデル管理、TVダッシュボードを利用するためのホームブリューアプリとして説明されています。READMEではstable-diffusion.cpp、PS5_Vulkan/PS5_Mesa（RADV）、ps5-homebrew-uiを基盤として挙げています。

## 依存関係

- README記載の基盤はstable-diffusion.cpp、PS5_Vulkan/PS5_Mesa（RADV）、ps5-homebrew-uiです。Nemotron-Labs-Imageはllama.cppを使うと記載されています。

## 実行条件

- READMEはPS5上での実行を説明し、`PPSA99377.zip`をコンソールの`/data/homebrew/`へ展開してShadowMountPlusでスキャンする方法、またはRecompStoreからのインストール方法を案内しています。投稿が述べるjailbreak必須条件は、添付READMEの確認範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、リリースの`PPSA99377.zip`をPS5の`/data/homebrew/`へ展開し、ShadowMountPlusでスキャンします。別の方法としてRecompStoreからインストールできます。起動後はTVに表示されるアドレスを、同じネットワーク上の端末のブラウザーで開きます。

## 変更履歴

- 2027-01-01: 初回登録

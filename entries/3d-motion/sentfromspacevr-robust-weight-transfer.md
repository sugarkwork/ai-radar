---
name: "Robust Weight Transfer for Blender"
genre: "3d-motion"
url: "https://github.com/sentfromspacevr/robust-weight-transfer"
repo: "sentfromspacevr/robust-weight-transfer"
license: "GPL-3.0"
stars: 510
language: "Python"
created: "2024-05-27"
updated: "2026-03-27"
forks: 35
open_issues: 15
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 59
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2129146258573140098"]
fetched_at: "2026-12-06T06:46:04.382195+00:00"
---

# Robust Weight Transfer for Blender

## 出来ること

- 公式READMEは、Blenderアドオンが体からウェイトを転送し、脚の間・胸部・脇などの問題箇所で追加のウェイトペイントによる平滑化作業をせずに滑らかな結果を得られると説明しています。これはREADMEに記載された機能・効果で、独立した実機検証ではありません。

## 目的・背景

- READMEによると、ウェイト転送コードはRobustSkinWeightsTransferCodeを基にしており、SIGGRAPH Asia 2023の「Robust Skin Weights Transfer via Weight Inpainting」に基づくアドオンです。README記載の変更点は、反転した法線への対応と、Point modeでのRobust Laplacian点群ラプラシアンによるリメッシュです。

## 依存関係

- READMEの開発用手順では、Blenderと同じPython版を使う場合、`pip install --no-deps --target deps -r requirements.txt`で依存関係を`deps`に導入します。Blender用と異なるプラットフォームやPython版のwheelを取得する場合は、`pip download --platform win_amd64 --python-version 310 --only-binary=:all: --no-deps -d whl -r requirements.txt`を実行し、取得したwheelの内容を`deps`へ展開する方法も記載されています。

## 実行条件

- READMEはBlenderアドオンであることを示しています。開発時の依存関係導入方法として、Blenderと同じPython版を使う方法と、Windows amd64・Python 3.10向けwheelを取得する例を掲載しています。ユーザー向けのインストール方法や対応Blender版はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはアドオンのチュートリアルとして作者のJinxxyページを案内しています。READMEにある依存関係の開発用導入手順は「依存関係」欄のとおりです。

## 変更履歴

- 2026-12-06: 初回登録

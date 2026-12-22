---
name: "Animated Drawings"
genre: "other"
url: "https://github.com/facebookresearch/AnimatedDrawings"
repo: "facebookresearch/AnimatedDrawings"
license: "MIT"
stars: 12819
language: "Python"
created: "2022-11-30"
updated: "2025-09-03"
forks: 1212
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 112956
archived: true
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Yarad_ai/status/2134307201367896568"]
fetched_at: "2026-12-21T19:24:11.140628+00:00"
---

# Animated Drawings

## 出来ること

- 手描きの人物画に注釈を付けてアニメーションを作成できます。READMEでは、対話ウィンドウでの表示、MP4および透過GIFへの出力、独自の描画画像からキャラクターを検出・セグメント化・リギングしてアニメーション化する手順を説明しています。独自画像の自動注釈には、付属の人物検出器と姿勢推定器を使うTorchServe構成が案内されています。

## 目的・背景

- 論文「A Method for Animating Children's Drawings of the Human Figure」に記載されたアルゴリズムの実装であり、独自に描いたキャラクターを使ったアニメーション作成ツールとしても提供されています。READMEは、作者が保守を続けられないため2025-09-03にリポジトリをアーカイブしたと説明しています。

## 依存関係

- READMEのインストール例はConda環境（Python 3.8.13）を作成し、リポジトリ内で `pip install -e .` を実行します。独自画像の自動注釈ではDocker上のTorchServe、またはREADMEに記載されたmacOS向けローカルTorchServe構成を利用します。依存パッケージの全一覧はここでは確認できません。

## 実行条件

- READMEではmacOS Ventura 13.2.1とUbuntu 18.04でテストしたとし、他のOSでは問題が起きる可能性を記載しています。Docker利用時はDocker Desktopが必要で、TorchServeがメモリ不足で起動しない場合はDockerコンテナに16GBを割り当てるよう案内しています。Apple M1/M2でアーキテクチャエラーが起きる場合のConda設定上の注意もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのREADMEに従い、Python 3.8.13のConda環境を作成して有効化し、リポジトリをcloneして `pip install -e .` を実行します。環境を有効化してリポジトリのルートでPythonを起動し、`from animated_drawings import render` と `render.start('./examples/config/mvc/interactive_window_example.yaml')` を実行すると対話ウィンドウを開く手順です。独自画像を使う場合、READMEはTorchServeを準備した後、examplesディレクトリで `python image_to_animation.py drawings/garlic.png garlic_out` を実行する例を掲載しています。

## 変更履歴

- 2026-12-22: 初回登録

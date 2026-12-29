---
name: "ComfyUI-Nemotron-Image"
genre: "image-gen"
url: "https://github.com/PedroMarinhoDev/ComfyUI-Nemotron-Image"
repo: "PedroMarinhoDev/ComfyUI-Nemotron-Image"
license: "GPL-3.0"
stars: 8
language: "Python"
created: "2026-11-25"
updated: "2026-11-25"
forks: 3
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 9642
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Research and evaluation use only」と記載しています。ライセンス本文や利用条件の詳細は添付資料に含まれず、GPL-3.0というAPIメタデータとの関係も確認できません。利用条件の詳細は不明です。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/toyxyz3/status/2125718636723851627"]
fetched_at: "2026-12-29T03:53:42.766060+00:00"
---

# ComfyUI-Nemotron-Image

## 出来ること

- READMEによると、Nemotron-Labs-Image-30B-A3BをComfyUI上で実行し、Nemotron Image GenerateノードでプロンプトからLATENTを生成、標準のVAE Decodeノードで画像に変換する構成です。READMEはモデルをautoregressive方式と説明し、拡散モデルではないとしています。

## 目的・背景

- 画像生成モデルをComfyUIでネイティブに使うためのリポジトリです。READMEは研究・評価用途のみと記載しています。

## 依存関係

- 添付READMEには、必要な依存パッケージやバージョンの記載がありません。

## 実行条件

- READMEは、掲載した20枚の生成例についてint8ファイル、seed 42、RTX 3090またはRTX 4090を使用したと説明しています。これは作者による生成例の説明で、独立した動作確認ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された構成では、Nemotron Image Generateノードにプロンプトを渡してLATENTを生成し、その出力をVAE Decodeノードに接続して画像化します。インストール手順やモデルファイルの取得・配置方法は添付READMEから確認できません。

## 変更履歴

- 2026-12-29: 初回登録

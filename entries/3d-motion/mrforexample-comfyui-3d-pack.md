---
name: "ComfyUI-3D-Pack"
genre: "3d-motion"
url: "https://github.com/MrForExample/ComfyUI-3D-Pack"
flags: ["unverified"]
risk_notes: "READMEの説明に基づく情報で、個別の手順や生成結果の実用性・再現性は未確認。READMEで前提条件が示されているのはWindows向けpre-buildsの環境（Windows 10/11、Python 3.12、CUDA 12.4、torch 2.5.1+cu124）など一部であり、全機能に共通する実行条件は不明。"
repo: "MrForExample/ComfyUI-3D-Pack"
stars: 3944
forks: 382
open_issues: 25
size_kb: 844909
language: "Python"
created: "2024-01-05"
updated: "2025-12-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/0x_rody/status/2130025491423691228"]
fetched_at: "2026-12-08T13:39:01.171223+00:00"
---

# ComfyUI-3D-Pack

## 出来ること

- ComfyUIに3D入力（メッシュやUVテクスチャなど）を扱うノード群を追加する。READMEには、単一画像からの3Dメッシュ生成、画像とメッシュを使ったテクスチャ生成、複数視点画像の生成、PartCrafterによるパーツ分割付き生成などが記載されている。これらはREADMEに記載された機能説明であり、独立した性能評価ではない。

## 目的・背景

- READMEでは、ComfyUIで画像・動画を生成するように3Dアセット生成を便利にすることを目的としている。

## 依存関係

- READMEの手動導入手順はComfyUIのルートディレクトリと、その配下の埋め込みPythonを前提にしている。InstantNGPおよびNeRFとMarching Cubesによる3DGSメッシュ変換ノードには、実行時にJIT torch C++ extensionをビルドするため、WindowsではVisual Studio Build Tools、Linuxではgccとg++が必要と記載されている。

## 実行条件

- README記載のpre-build対象環境はWindows 10/11、Python 3.12、CUDA 12.4、torch 2.5.1+cu124。該当するpre-buildがない場合はビルドスクリプトが起動すると説明されている。全ノード共通の必要環境や各モデルの必要VRAMは、確認できたREADME内容からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動導入の場合、ComfyUIの `custom_nodes` ディレクトリで `git clone https://github.com/MrForExample/ComfyUI-3D-Pack.git` を実行し、リポジトリ内でComfyUIの埋め込みPythonを使って `-s -m pip install -r requirements.txt`、続けて `install.py` を実行する。READMEにはComfyUI-Managerからの導入方法も記載されている。

## 変更履歴

- 2026-12-08: 初回登録

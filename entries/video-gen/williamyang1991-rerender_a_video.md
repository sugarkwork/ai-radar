---
name: "Rerender A Video"
genre: "video-gen"
url: "https://github.com/williamyang1991/Rerender_A_Video"
repo: "williamyang1991/Rerender_A_Video"
license: "unknown"
stars: 2999
language: "Jupyter Notebook"
created: "2023-05-08"
updated: "2024-03-09"
forks: 194
open_issues: 54
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9318
archived: false
flags: ["unverified"]
risk_notes: "README記載の必要VRAMは24GB。WindowsではCUDA、Git、Visual StudioとWindows SDKの準備が必要とされる。READMEに示された効果・動作は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134174391277936717"]
fetched_at: "2026-12-22T11:13:25.864328+00:00"
---

# Rerender A Video

## 出来ること

- 公式READMEは、テキストプロンプトに基づき既存動画を変換するPyTorch実装として紹介している。キーフレーム変換と全フレームへの伝播を組み合わせ、フレーム間の形状・質感・色の一貫性を保つ設計と説明している。READMEは再学習や最適化なしでの利用、ControlNetやLoRAとの互換性も特徴として挙げている。これらはREADME上の説明であり、独立した性能検証結果ではない。

## 目的・背景

- READMEの概要では、画像拡散モデルを動画へ適用する際のフレーム間の時間的一貫性の課題に対し、キーフレーム翻訳と全動画翻訳を組み合わせる手法を提案している。論文はSIGGRAPH Asia 2023 Conference Proceedingsとして記載されている。

## 依存関係

- READMEはPyTorch CUDA環境でのpip導入、またはenvironment.ymlを使ったconda環境作成を案内している。導入時にpython install.pyを実行し、必要なモデルを./modelsへ取得すると記載。依存パッケージの詳細はrequirements.txtとenvironment.ymlを参照。

## 実行条件

- README記載では24GB VRAMが必要。インストール先のパスは英字またはアンダースコアのみを使うよう案内している。WindowsではCUDA、Git、Windows 10/11 SDKを含むVisual Studioが必要とされる。動画処理でffmpegが必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: リポジトリをサブモジュール込みでcloneし、ディレクトリへ移動。PyTorch CUDA環境ならpip install -r requirements.txt、またはconda env create -f environment.ymlとconda activate rerenderを実行する。続けてpython install.pyで必要モデルを取得し、python rerender.py --cfg config/real2sculpture.jsonでデモを実行する。WebUIの場合はpython webUI.pyを起動し、README記載の追加モデルを./models/へ配置して動画とプロンプトを入力する。

## 変更履歴

- 2026-12-22: 初回登録

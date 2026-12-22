---
name: "Fysiverse-3D-SimReady"
genre: "3d-motion"
url: "https://github.com/Fysics-AI/Fysiverse-3D-SimReady"
repo: "Fysics-AI/Fysiverse-3D-SimReady"
stars: 8
forks: 0
open_issues: 0
size_kb: 24514
language: "JavaScript"
created: "2026-07-14"
updated: "2026-09-29"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134906723337159130"]
fetched_at: "2026-12-21T07:12:52.911367+00:00"
---

# Fysiverse-3D-SimReady

## 出来ること

- 作者の説明では、RGB画像への物体アノテーションからセグメンテーション、シーングラフ生成、3Dシーン再構成を行う。物理目標をシミュレーション計画に変換し、SAPIEN/Blenderランナーでの実行も選択できる。任意の3DGS背景生成とWebビューアーを備える。効果と動作は独立検証していない。

## 目的・背景

- 画像から再構成した物体を物理シミュレーションに利用できるシーンとしてまとめることを目的とする。READMEではオープンソース部品と、言語推論・画像補完用の外部APIを組み合わせる構成と説明している。

## 依存関係

- 環境構築、外部リポジトリ、重み、レンダリング・シミュレーション依存関係は docs/INSTALL.md を参照。シミュレーション支援にはDashScopeのQwenまたは互換APIを設定できる。3DGS背景にはSeedreamまたはQwenのAPIキー、3DGRUT、GaussianSplats3DとNode.js依存関係が必要。Codex CLIは任意のバックエンド。

## 実行条件

- READMEはシェルスクリプトとPython 3による起動例を掲載。OSの対応範囲、必要なGPU・メモリの最低条件はREADMEでは不明。シミュレーションには衝突アセットを含む完全なローカルセッションが必要。3DGS背景は既定で無効。APIキーはGitにコミットしない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- docs/INSTALL.md に従って環境とAPIキーを設定する。リポジトリ内で ./launch_gradio_app.sh を実行し、表示されたローカルURLを開く。RGB画像をアップロードし、boxまたはpointで物体を指定する。必要なら地面の点を追加し、Run Segmentationを押す。Scene graph statusの完了後にRun 3D Inferenceを押す。Output filesから結果を取得する。物理計画だけを生成する場合は python3 simulator/run_simulator_assistance.py --session sessions/<session_id> --goal "物理目標" --mode single --no-run を使う。

## 変更履歴

- 2026-12-22: 初回登録

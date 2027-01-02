---
name: "SkyCUA"
genre: "agent-framework"
url: "https://github.com/Accio-org/SkyCUA"
flags: ["unverified"]
risk_notes: "READMEには必要なGPU機種・VRAM容量の記載がなく、一般向けGPUでの動作速度や実行可能性は確認できない。"
repo: "Accio-org/SkyCUA"
stars: 1369
forks: 85
open_issues: 22
size_kb: 79040
language: "Python"
created: "2026-12-30"
updated: "2026-12-31"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2139159413416243236"]
fetched_at: "2027-01-02T09:56:49.538078+00:00"
---

# SkyCUA

## 出来ること

- 画面画像と指示文を受け取り、構造化された操作アクションを返す。利用側のアプリケーションがアクションを実行し、次の画面を渡す構成。READMEにはデスクトップ、Web、モバイル、ゲームのデモが掲載されている。

## 目的・背景

- SkyCUAはリアルタイム computer-use agent を目指すプロジェクト。READMEは、共有バックボーンを使うSkyCUA vLLM engineが高速アクション経路とvLLM生成を統合し、ターン間で視覚特徴を再利用すると説明している。

## 依存関係

- vLLM構成ではCUDAビルドツールチェーン、uv、Python 3.12を使用し、requirements-vllm.txtがSkyCUA、固定バージョンのvLLM wheel、Flash Linear Attentionを導入するとREADMEに記載。Transformers構成はPython 3.12の新規環境とconstraints.txtを使う。

## 実行条件

- READMEのvLLM quick startはLinux x86-64とCUDAビルドツールチェーンを指定。MODELにはSkyCUA-27Bの完全なディレクトリを指定する。初回起動時にカーネルをコンパイルする。必要なGPU機種・VRAM容量はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートでPython 3.12の仮想環境を作り、requirements-vllm.txtを導入する。MODELをSkyCUA-27Bのディレクトリに設定して `skycua-serve --model "$MODEL" --backend vllm` を実行する。別ターミナルで `/readyz` がreadyを返すまで待ち、examples/predict.pyから画像と指示文を渡す。READMEにはTransformers backendと単一画像のローカル推論例もある。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "Agentic Video Control Cookbook"
genre: "video-gen"
url: "https://github.com/haoz19/agentic-video-control-cookbook"
repo: "haoz19/agentic-video-control-cookbook"
license: "Apache-2.0"
stars: 66
language: "Python"
created: "2026-12-31"
updated: "2027-01-01"
forks: 4
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 42940
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Unofficial reproduction」で、Latent Space Programmingのデモ効果を主に再現し、完全な手法ではないと説明している。重みのダウンロードはログイン不要とある一方、スロットリングの可能性も記載。README抜粋にない残りの実行条件、依存関係の詳細、ライセンス条件はここでは確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Machinedelusion/status/2138722609093365941"]
fetched_at: "2027-01-01T21:21:32.708585+00:00"
---

# Agentic Video Control Cookbook

## 出来ること

- READMEの説明では、入力方法として、画像上に描くパス、途中で入力するテキスト、時刻付きのキー・マウス操作を使うレシピがある。コーディングエージェントが粗いドラフトを作り、MiniMax-H3がそれを描き直す構成。作者は重みを学習させない方式と説明している。

## 目的・背景

- 動画生成の候補を、人が読めるパス、領域、粗い3Dシーン、キー入力などで指定できるようにすることを掲げる。READMEはLatent Space Programmingの非公式再現で、デモ効果の再現を主眼とし、完全な手法の再現ではないと明記している。

## 依存関係

- READMEの手動手順では、リポジトリをcloneし、`pip install -e . --extra-index-url https://download.pytorch.org/whl/cu128`を実行する。MiniMax-H3上で動作すると記載。依存パッケージの全一覧は提示されたREADME抜粋から確認できない。

## 実行条件

- READMEにあるコマンドはLinux/macOS形式のシェル記法。粗いドラフトの生成はGPU不要と説明されている。動画生成に必要なGPU・VRAM・OS条件は提示されたREADME抜粋では確認できない。重みはログインなしでダウンロードできるが、ダウンロードがスロットリングされる場合があるとの記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動の場合: `git clone https://github.com/haoz19/agentic-video-control-cookbook`、`cd agentic-video-control-cookbook`、`pip install -e . --extra-index-url https://download.pytorch.org/whl/cu128`。ドラフト生成は`python -m h3control draft examples/drag/boat.json`、動画生成は`python -m h3control run examples/drag/boat.json`。READMEは出力先を`out/drag_boat/`と案内している。

## 変更履歴

- 2027-01-01: 初回登録

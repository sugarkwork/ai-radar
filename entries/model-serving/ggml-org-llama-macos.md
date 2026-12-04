---
name: "Llama"
genre: "model-serving"
url: "https://github.com/ggml-org/Llama-macOS"
repo: "ggml-org/Llama-macOS"
license: "MIT"
stars: 1885
language: "Swift"
created: "2025-06-30"
updated: "2026-11-27"
forks: 160
open_issues: 18
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 2855
archived: false
flags: ["unverified"]
risk_notes: "READMEでは「データがMacから出ない」と説明されているが、この主張は独立に検証していない。ネットワークアクセスを「This network」にすると認証なしで同一ネットワークから到達できるとREADMEに記載されているため、信頼できるネットワークでのみ使うこと。自然言語の対応範囲はREADMEに記載がなく不明。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/abir35627/status/2126641124035244235"]
fetched_at: "2026-11-28T17:37:08.673548+00:00"
---

# Llama

## 出来ること

- macOS上でローカルLLMを動かすメニューバーアプリ。内蔵WebUIでのチャット、他アプリからの接続、APIの直接利用に対応する。READMEによると、既存のllama.cppモデルを自動表示し、Hugging Face上のGGUFモデルをインストールできる。モデルは要求時に読み込まれ、アイドル時にアンロードされる。

## 目的・背景

- llama.cppを基盤に、Mac上でモデルをローカル実行するためのアプリ。READMEはモデル実行がMac内で完結し、データが外部へ出ないと説明しているが、独立検証はしていない。

## 依存関係

- llama.cppがインストール済みならそれを使用し、未導入の場合はMac向けの事前ビルドバイナリをインストールするとREADMEにある。追加の依存関係はREADMEで確認できない。

## 実行条件

- macOS向け。アプリはHomebrewのcask（brew install --cask llama-app）またはGitHub Releasesから入手できる。モデルと設定により必要なハードウェア条件は異なるが、具体的な対応範囲はREADMEに記載されていない。

対応言語: モデルの自然言語対応範囲はREADMEに記載がなく不明。（出典: https://github.com/ggml-org/Llama-macOS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `brew install --cask llama-app` またはGitHub Releasesからインストールする。
2. アプリで推奨モデルを選ぶか、Hugging FaceのGGUFモデルをインストールする。
3. 内蔵WebUI、他アプリ、またはAPIからモデルを利用する。
4. 設定を変更する場合は `~/.config/llama/models.user.ini` にモデル別の設定を記載する。ネットワーク公開時は設定とREADMEの注意事項を確認する。

## 変更履歴

- 2026-12-04: 初回登録

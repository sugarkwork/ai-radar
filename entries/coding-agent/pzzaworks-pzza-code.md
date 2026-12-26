---
name: "PzzaCode"
genre: "coding-agent"
url: "https://github.com/pzzaworks/pzza-code"
repo: "pzzaworks/pzza-code"
license: "MIT"
stars: 9
language: "TypeScript"
created: "2026-09-03"
updated: "2026-12-25"
forks: 2
open_issues: 0
commits_30d: 77
commit_cadence: "daily"
commits_90d: 100
size_kb: 29670
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べたOpus 5.6／GPT-6.3 Astraの相互レビュー手順、0.84ドルの費用、脆弱性発見例は独立確認されていない。READMEはデスクトップアプリの実行条件をmacOS Apple Siliconとし、リモートデバイスはApple Silicon MacまたはLinuxとしている。投稿中の「29種」はREADME記載と一致するが、READMEでは20種を通常対応、9種を限定サポートとしている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136662734553116819"]
fetched_at: "2026-12-26T15:51:46.531045+00:00"
---

# PzzaCode

## 出来ること

- PzzaCodeは、Claude Code、Codex、OpenCodeなどのコーディングエージェントや通常のシェルを、tmuxセッションに接続したターミナルタイルとしてグリッド表示するmacOSアプリ。READMEはエージェント29種を掲載し、うち20種を通常対応、9種を限定サポートとしている。複数エージェントをそれぞれgit worktreeで動かして同じ依頼を競走させる機能、差分の行単位レビュー、セッションの引き継ぎも記載されている。アプリを閉じた際はtmuxから切り離され、セッションは継続するとREADMEは説明している。

## 目的・背景

- 複数ベンダーのコーディングエージェントやシェルを一つの画面で扱い、ローカルまたはSSH接続した端末上で作業を並行させるためのツール。投稿者はClaude CodeとCodex／OpenCodeを組み合わせる4通りの手順と、小規模ECデモでのレビュー結果を紹介しているが、そのモデル名・費用・発見内容は投稿者の報告であり、独立確認された実測としては扱わない。

## 依存関係

- READMEのソースビルド要件はNode.js 18以降、npm、tmux、Rust toolchain、Xcode Command Line Tools、CMake。音声入力のネイティブ部分はwhisper.cppをビルドすると記載。初回セットアップはHomebrewでNode.jsとtmuxを導入すると説明されている。

## 実行条件

- デスクトップアプリはmacOS Apple Silicon向け。READMEによれば、SSHで追加するリモート端末はApple Silicon MacまたはLinux。各端末で利用するエージェントのCLIは、その端末に別途インストールする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入方法は、macOS Apple Silicon版をダウンロードして起動するか、`brew install --cask pzzaworks/tap/pzzacode` を実行すること。初回セットアップでNode.jsとtmuxの導入および必要なmacOS権限の設定を行う。別端末はアプリの「Add a device」からSSH経由で追加する。

## 変更履歴

- 2026-12-26: 初回登録

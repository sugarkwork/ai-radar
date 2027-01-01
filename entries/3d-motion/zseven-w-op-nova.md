---
name: "OP Nova · 星启"
genre: "3d-motion"
url: "https://github.com/ZSeven-W/op-nova"
repo: "ZSeven-W/op-nova"
license: "MIT"
stars: 127
language: "Rust"
created: "2026-12-23"
updated: "2026-12-31"
forks: 23
open_issues: 4
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 64167
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/FiniYang/status/2138635337635434920"]
fetched_at: "2026-12-31T23:51:28.513266+00:00"
---

# OP Nova · 星启

## 出来ること

- 2D・3Dゲーム向けの制作エンジン。READMEでは、3Dシーンの作成、GLBやglTF 2.0モデルの読み込み、3D素材ワークスペースでの部品の位置・回転・サイズ・色の編集とGLB出力を案内している。外部モデルは静的姿勢でプレビューされ、OP形式の部品としては編集できない。

## 目的・背景

- ゲームの企画、素材制作、試遊、パッケージングを同じプロジェクト内で行うことを掲げる、Rust製のAIネイティブゲームエンジン。READMEによると、エディター、CLI、16個のMCPツールが同じプロジェクトを読み書きし、Jian UIがエディターと3Dビュー、OP Studioがモデル編集と書き出しを担う。

## 依存関係

- AI機能では外部CLI、ログイン状態、プラットフォームSDKなどを利用者が準備する場合がある。Linux版はVulkanまたはOpenGLドライバーと中国語フォントが必要で、ファイルダイアログやファイル操作などにzenity、xdg-utils、クリップボードにwl-clipboardまたはxclipを使う。

## 実行条件

- README記載のv0.3.2デスクトップ配布物は、macOS 14以降のApple Silicon、Windows 10/11 x64、Linux x86-64向け。Linuxの構築環境はUbuntu 24.04。ソースからのビルドにはGit、Rust stable、Xcode、Python 3が必要で、Windowsプレーヤーを内蔵する場合はZig 0.15.2も必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- v0.3.2の対象OS向け配布物をREADMEのダウンロード案内から取得し、解凍して起動する。3D素材を扱う場合は3Dワークスペースで部品を編集してGLBを書き出すか、PNG、JPEG、WebP、GLBまたは自包含みのglTF 2.0をインポートする。外部モデルは内蔵リソースと非圧縮メッシュを使うよう案内されている。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "Unrender"
genre: "3d-motion"
url: "https://github.com/chingswy/unrender"
repo: "chingswy/unrender"
stars: 285
forks: 17
open_issues: 1
size_kb: 3312
language: "Python"
created: "2026-12-06"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136235724068491330"]
fetched_at: "2026-12-25T05:12:00.368149+00:00"
---

# Unrender

## 出来ること

- 写真1枚または複数枚から、Blender Pythonでシーンを構築するエージェントスキル。Cyclesで元写真のカメラに合わせたレンダリングや、ターンテーブル、カメラ周回、道路走行などの別視点の動画を制作する。作者は寝室、橋、カモメ、トンネルの制作例を掲載している。

## 目的・背景

- カメラ、配置、形状、素材、照明、カメラ効果を段階的に構築する。各段階で写真との比較と別視点からの確認を行う設計。シーンコードを基準に編集・再構築し、画像に見えない部分には生成画像を用いて不一致を記録する方針を示している。

## 依存関係

- READMEではBlender 5.1、Python 3.12、requirements.txtの依存パッケージ、FFmpeg、FFprobe、tmux、Codex CLIを要求する。インストール手順はtmux-agent-teamも配置する。Claude Code向けの配置オプションもある。

## 実行条件

- 作者はBlender 5.1.2で作例を確認したと記載。初回実行時にBlenderとPythonのパスをenvに記録する。作例を実行する際はBLENDERとPYTHONに実行ファイルを指定する。対応OSの明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動手順に従い、unrenderとtmux-agent-teamをエージェントのskillsディレクトリへcloneする。依存要件を準備し、エージェントに `/unrender road.jpg and render a video of driving` のように入力する。READMEでは写真からのネットワークによる再構成や既存モデルの読み込みを避け、コードで形状を構築する方針を指定している。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Blender to Web"
genre: "3d-motion"
url: "https://github.com/cth9191/blender-to-web"
repo: "cth9191/blender-to-web"
stars: 505
forks: 68
open_issues: 1
size_kb: 26970
language: "Python"
created: "2026-09-12"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134013077418844620"]
fetched_at: "2026-12-23T12:53:13.133849+00:00"
---

# Blender to Web

## 出来ること

- Blenderでの分担モデリングと、モデルをWeb向けに変換する2つのエージェントスキルを提供する。Web変換では形状の削減、材質のベイク、メッシュ圧縮、ページ用マニフェスト生成を扱う。

## 目的・背景

- 映像用モデルの外観をできるだけ維持しながらブラウザーで扱える形に変換する。作者は部品定義を基準とした制作と、別エージェントによる検査を組み合わせている。

## 依存関係

- Claude Codeなどのスキル対応エージェント、Blender 5.x、Python 3.10以上、Pillowが必要。Web用スキルにはNode.js 20以上、動画作業にはffmpegを使用する。

## 実行条件

- Blenderはウィンドウを開かずに使用する。Codex向けインストールにはinstall.pyの--codexを指定する。Web用スクリプトではインストール先のscriptsディレクトリでnpm installを一度実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、blender-to-webへ移動して `python install.py --codex` を実行する。Web用スクリプトの依存関係を導入後、新しいセッションでblender-by-partsスキルを指定し、対象物・用途・仕上げ水準・プロジェクトフォルダーを伝える。モデル完成後はblender-to-webスキルにモデルのパスとページの要件を指定する。

## 変更履歴

- 2026-12-23: 初回登録

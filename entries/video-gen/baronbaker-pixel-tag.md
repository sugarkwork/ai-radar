---
name: "pixel-tag"
genre: "video-gen"
url: "https://github.com/baronbaker/pixel-tag"
repo: "baronbaker/pixel-tag"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1752
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2137428335625932898"]
fetched_at: "2026-12-28T10:56:22.166241+00:00"
---

# pixel-tag

## 出来ること

- JSONのストーリーボードに動作を並べ、ピクセルマスコットの動きを作成できる。名前の文字を描かせるほか、録画した署名のストロークを順番とリズムに沿って描き直す手順が記載されている。コンタクトシートで全体を確認してから、透明動画、グリーンスクリーン動画、WebM、GIFに書き出せるとREADMEは説明している。

## 目的・背景

- 動画のタグ、イントロやアウトロ、配信ステッカー、マスコット向けの素材を作るためのツールとして紹介されている。Claude skillとして自然文から依頼でき、スクリプト単体でも利用できるとREADMEにある。

## 依存関係

- READMEによると、初回実行時にffmpegを含む必要なものを自動でインストールする。個別の依存パッケージ一覧はREADMEに記載されていない。

## 実行条件

- Python 3.9以降が必要。README記載の手順ではGitHubリポジトリをcloneして利用する。Claude Codeではリポジトリを`~/.claude/skills/pixel-tag`へcloneする方法も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして`cd pixel-tag`。名前を入力する例は`python scripts/pixel_tag.py render examples/love-letter.json --name Priya --out out/`。ストーリー全体のプレビューは`python scripts/pixel_tag.py proof story.json --out out/`で作成できる。署名を使う場合は`python scripts/trace_handwriting.py signature.mp4 --out strokes.json`の後、`python scripts/pixel_tag.py render examples/angry-eraser.json --strokes strokes.json --out out/`を実行する。

## 変更履歴

- 2026-12-28: 初回登録

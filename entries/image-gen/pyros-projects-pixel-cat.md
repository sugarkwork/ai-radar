---
name: "pixel-cat"
genre: "image-gen"
url: "https://github.com/pyros-projects/pixel-cat"
repo: "pyros-projects/pixel-cat"
license: "MIT"
stars: 20
language: "Python"
created: "2026-11-20"
updated: "2026-11-21"
forks: 2
open_issues: 32
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 68
size_kb: 106601
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2135435203552174499"]
fetched_at: "2026-12-23T04:46:33.138156+00:00"
---

# pixel-cat

## 出来ること

- 画像、GIF、動画、スプライトシートをピクセルアートへ変換できます。READMEには推奨・グリッド・忠実変換などのモード、名前付きパレットや独自色の指定、PNG・GIF・MP4・WebMへの出力が記載されています。ローカルのスタジオで描画・アニメーション編集もできます。

## 目的・背景

- READMEでは、エージェントがシェルコマンドとJSONで操作でき、処理はローカルで行われるツールとして説明されています。画像変換やアニメーション制作をCLIやスタジオから行う用途です。

## 依存関係

- Python 3.11以上とuvが必要です。エージェントスキル経由の初回導入にはgitとuvが必要とREADMEにあります。動画入力、MP4・WebM出力、film機能にはFFmpegが必要です。

## 実行条件

- README記載の手動実行手順は、リポジトリをcloneして`uv sync --locked`を実行し、`uv run pixel-cat convert`で変換します。スキル導入にはNode.js 22.20以上が必要です。READMEはオフライン動作とネットワーク呼び出しなしを説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```sh
git clone https://github.com/pyros-projects/pixel-cat && cd pixel-cat
uv sync --locked
uv run pixel-cat convert examples/images/lake.png -o output/lake.png
```

## 変更履歴

- 2026-12-23: 初回登録

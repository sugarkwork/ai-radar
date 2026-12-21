---
name: "build-live2d"
genre: "coding-agent"
url: "https://github.com/stvlynn/build-live2d"
repo: "stvlynn/build-live2d"
license: "MIT"
stars: 56
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 5699
archived: false
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2134596397509054674"]
fetched_at: "2026-12-21T01:13:17.033009+00:00"
---

# build-live2d

## 出来ること

- Live2Dキャラクターのレイヤーアート、Cubismリギング、ジェスチャーアニメーション、VTube Studio設定に関するエージェント向け手順を提供する。README掲載のPythonスクリプトは、model3.json等の参照アセットや重複キー割当の確認、CSVに記録した幅の偏差チェック、PNG連番を比較するHTML生成を行う。スクリプトはランドマーク抽出やモデルのレンダリングを行わず、画像生成、ネイティブ編集、実行時再生には別ツールが必要。

## 目的・背景

- Live2Dキャラクターの制作とレビューをエージェントの手順で支援するプロジェクト。READMEは、生成画像、レンダリング済みフレーム、目視確認したフレームを分けて報告し、対象クライアントでテストするよう案内している。

## 依存関係

- READMEによると、Skills CLI導入にはNode.jsとnpxが必要。監査スクリプトはPython 3で実行する。キャラクターモデルとLive2Dアプリケーションは別途用意する。

## 実行条件

- README記載の導入コマンドは `npx skills add stvlynn/build-live2d --skill build-live2d`。監査例は `python3 scripts/audit.py model Avatar/Avatar.model3.json --vts Avatar/Avatar.vtube.json`、幅チェックは `python3 scripts/audit.py widths examples/widths.csv seam cap --limit 4`、比較HTML生成は `python3 scripts/audit.py frames before reference after --count 78 --out compare.html`。比較用には同じサイズのPNGを001.pngから078.pngまでの名前で3つのディレクトリに置き、生成HTMLから矢印キーでコマ送りする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトディレクトリでSkills CLIコマンドを実行し、導入後 `npx skills list` でスキルを確認する。監査スクリプト単体を試す場合はリポジトリを取得してREADME掲載の `python3 scripts/audit.py widths examples/widths.csv seam cap` を実行する。

## 変更履歴

- 2026-12-21: 初回登録

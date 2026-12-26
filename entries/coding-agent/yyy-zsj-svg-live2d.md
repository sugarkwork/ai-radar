---
name: "SVG Live2D Studio"
genre: "coding-agent"
url: "https://github.com/YYY-ZSJ/svg-live2d"
repo: "YYY-ZSJ/svg-live2d"
license: "MIT"
stars: 147
language: "JavaScript"
created: "2026-12-03"
updated: "2026-12-18"
forks: 12
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 417730
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・性能説明は作者による記載であり、独立した動作確認ではない。実用性・再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136492164100345965"]
fetched_at: "2026-12-26T04:24:52.711206+00:00"
---

# SVG Live2D Studio

## 出来ること

- READMEによると、立ち絵を編集可能なSVGレイヤーに分け、ブラウザーでパス、グラデーション、描線、レイヤー順を編集できます。肩・肘・首の関節や髪先・ペンダントの遅延動作を設定し、まばたき、視線、呼吸、ジェスチャーをタイムライン上で組み合わせる手順が記載されています。MP4、ループGIF、Spine 4.2向けの逐帧版または編集可能骨格版への書き出しも案内されています。AIエージェントに画像から部位や支点を判断させ、リグ設定や試行・確認を行わせる使い方は作者の説明です。

## 目的・背景

- 立ち絵を編集可能なベクター素材として再構成し、リグと動きを設定してループアニメーションや編集用工程として出力するためのStudioおよび関連Skillを提供しています。

## 依存関係

- READMEでは、Studioのオフライン版は解凍後にChromeまたはEdgeでindex.htmlを開く方法が案内されています。Windows向け便携ツール集にはPython、Node.js、Chromium、FFmpegが含まれるとの記載があります。

## 実行条件

- README記載のソースからの操作例ではNode.js 22以上を使用します。Windows向け便携版は解凍後にsvg-live2d.cmd doctorを実行する案内があります。Studioのオフラインページ自体はAIを呼び出さないとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows向け例では、便携版の解凍ディレクトリでPowerShellを開き、`.[0m\svg-live2d.cmd doctor`、`.[0m\svg-live2d.cmd init my-sprite`、`.[0m\svg-live2d.cmd video my-sprite --out my-sprite/loop.mp4`、`.[0m\svg-live2d.cmd gif my-sprite/loop.mp4 my-sprite/loop.gif`の順に実行します。StudioでSpine用に出力する場合は、工程を開いて「エクスポートアニメーション」から逐帧版または編集可能骨格を選び、出力したZIP内のskeleton.jsonをSpineで読み込む手順が記載されています。

## 変更履歴

- 2026-12-26: 初回登録

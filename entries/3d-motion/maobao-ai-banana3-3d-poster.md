---
name: "banana3-3d-poster"
genre: "3d-motion"
url: "https://github.com/maobao-ai/banana3-3d-poster"
repo: "maobao-ai/banana3-3d-poster"
license: "MIT"
stars: 233
language: "Python"
created: "2026-12-11"
updated: "2026-12-15"
forks: 26
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 4020
archived: false
flags: ["unverified"]
risk_notes: "60fps出力や商品・人物の細部の再現度99.6%はREADMEにある作者の主張で、独立した実測結果は確認していない。AntigravityとNano Banana 3の利用条件・料金はREADMEに記載がない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133887702944670149"]
fetched_at: "2026-12-24T05:19:47.338302+00:00"
---

# banana3-3d-poster

## 出来ること

- 静止した人物写真や商品画像から、景深に応じたRGBA画像レイヤーを作り、空間文字や前後のレイヤー配置を加えた動画ポスターを作るためのAgent Skill。READMEはNano Banana 3によるレイヤー分割と背景補完、HyperFramesによる動画レンダリングを説明し、出力例として60fpsのMP4を挙げている。60fpsや再現度に関する数値は作者の説明で、独立確認済みではない。

## 目的・背景

- 商品や人物の細部をAIによる再描画で変えずに、静止画へ立体的な文字や動きを加える用途を掲げる。READMEによると、verify_poster_layers.pyでレイヤー位置を補正し、商品・人物の内部を元画像から貼り戻す設計。作者は商品主体の再現度を99.6%と記載しているが、その測定条件や独立検証は確認していない。

## 依存関係

- README記載のPython依存パッケージはpillow、numpy、opencv-python。Node.js 18以上、HyperFrames、FFmpegも必要。画像レイヤー生成にはGoogle Antigravityに内蔵されたNano Banana 3を使う。

## 実行条件

- READMEではPython 3.10以上を要求し、requirements.txtから依存関係を導入する手順を示している。Node.js 18以上とFFmpeg（システムPATHへの登録）が必要。Antigravityのグローバルスキルまたはプロジェクト内の.agent/skillsへの配置方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Antigravityに写真または商品画像を渡し、作りたいポスターを自然文で指定する。READMEの処理手順は、タスク用ディレクトリと文案・レイアウトを作成し、最大3並列でRGBAレイヤーを生成、verify_poster_layers.pyで位置を補正して元画像の細部を貼り戻し、poster_config.jsonとHyperFramesプロジェクトを作成してMP4をレンダリングする、という流れ。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "CozyClay"
genre: "video-gen"
url: "https://github.com/HaD0Yun/CozyClay"
repo: "HaD0Yun/CozyClay"
license: "AGPL-3.0"
stars: 1881
language: "JavaScript"
created: "2026-07-28"
updated: "2026-12-16"
forks: 226
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 397513
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順・機能・効果は独立した実機検証をしておらず、実用性と再現性は未確認。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AKhomssi/status/2132710745959989609"]
fetched_at: "2026-12-16T01:37:14.313231+00:00"
---

# CozyClay

## 出来ること

- 作者のREADMEでは、3Dシーンに建物・小道具・照明・人物を配置し、文章で動きを指定し、タイムラインにショットを追加してカメラ位置や動きを設定できると説明している。File › Exportから、ショットごとの動作説明を含むAI動画モデル向け参照動画とプロンプトのZIP、タイムライン全体の深度動画、MP4を書き出せるとしている。Alt（MacではOption）を押しながら書き出すと、キーフレーム素材、深度・法線画像、ストーリーボード、OTIOカットリストも含まれるとの説明がある。これらはREADMEに記載された作者の機能説明で、独立実測ではない。

## 目的・背景

- 作者は、文章プロンプトだけではシーン全体の立ち位置・動き・カメラ・カットを指定しきれず、AI動画の生成をやり直すと費用がかかるため、先に3Dで構成を決めて参照として渡すことを目的としている。生成結果が意図したカメラや動きに従うという効果は作者の説明であり、独立検証していない。

## 依存関係

- READMEのクイックスタートではNode.js 22.19以上とChromiumブラウザーが必要とされる。GPU、Python、モデルのダウンロードは不要との記載がある。

## 実行条件

- READMEには、`npx cozyclay`で起動する方法と、macOS 12以降（Apple siliconまたはIntel）およびWindows向けアプリの案内がある。AIエージェント連携は、スタジオ内のAgent panel、MCPサーバー（`npx -y cozyclay mcp`）、またはターミナルから利用できると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.19以上とChromiumブラウザーを用意する。2. `npx cozyclay`を実行してスタジオを起動する。3. シーン、登場物、動きを作り、タイムラインにショットを置いてカメラを設定する。4. File › ExportからAI video reference、Depth、またはVideoを書き出す。以上はREADME記載の手順で、実用性・再現性は未確認。

## 変更履歴

- 2026-12-16: 初回登録

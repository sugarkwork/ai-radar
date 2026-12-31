---
name: "Introducing Strands Decider v2: open, calibrated system one models"
genre: "agent-framework"
url: "https://strandsagents.com/blog/introducing-strands-decider-v2/"
published: "2026-11-23"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2125937629262971132"]
fetched_at: "2026-12-31T07:40:36.677566+00:00"
---

# Introducing Strands Decider v2: open, calibrated system one models

## テーマ

- 既知の選択肢から判断し、文章を生成せず各選択肢の確率を返すStrands Decider v2の紹介。

## 著者の主張

- 著者らは、v2がGemma 4ベースの5サイズで公開され、選択肢トークンの直接スコアリング、prefix-bidirectional attention、共有コンテキストの再利用を採用したと説明する。記事では31Bモデルの6つの公開テキストベンチマーク平均を82.1、v1 26B-A4Bを70.0と報告し、ECEをそれぞれ0.027、0.062としている。ツール選択、分類、回答の根拠確認などの用途例と、ローカルサーバーの起動およびHTTPリクエスト例も掲載されている。これらの性能値や効果は記事著者の報告であり、独立実測として扱わない。

## 裏取り・注意点

- 記事本文と公式GitHubリポジトリを確認。記事は2026-11-23公開と表示されている。記事が示す実行例はモデルサーバーの起動とHTTP呼び出しで、実機での動作や報告値の再現性はこの確認では検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Strands Agents公式ブログ](https://strandsagents.com/blog/introducing-strands-decider-v2/)
[公式GitHubリポジトリ](https://github.com/strands-labs/strands-decider)

## 変更履歴

- 2026-12-31: 初回登録

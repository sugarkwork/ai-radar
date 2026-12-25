---
name: "motiscope"
genre: "coding-agent"
url: "https://github.com/KumarSashank/motiscope"
flags: ["unverified"]
risk_notes: "対応OSとバージョン別の制約は添付READMEの範囲では不明。計測精度・生成品質は作者の説明と作例に基づく。"
repo: "KumarSashank/motiscope"
stars: 142
forks: 8
open_issues: 1
size_kb: 10098
language: "Python"
created: "2026-07-08"
updated: "2026-07-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/yttySs/status/2135555464293486987"]
fetched_at: "2026-12-25T01:31:59.341421+00:00"
---

# motiscope

## 出来ること

- 作者によると、画面録画から動きのタイミングを計測し、選択したキーフレームをコーディングエージェントに渡す。GSAP、CSS、Framer Motion、Lottie向けのコード生成と、録画からのランディングページ再構築を支援する。

## 目的・背景

- 静止画では分からない動作時間、イージング、区切り、ずれ、ループ周期を数値解析で取得する。アニメーションの種類や対象要素の判別はエージェント側が担当する。

## 依存関係

- Python 3、ffmpeg、ffprobe。READMEではPython標準ライブラリを使用し、クラウド、npm、アカウントは不要と説明している。コード再構築には対応するエージェントを使用する。

## 実行条件

- Claude Codeプラグイン、またはCodex、Cursor、AGENTS.md対応エージェント向けスキルとして導入する。入力はローカルの .mp4、.mov、.webm、.mkv、.m4v、.avi、.gif。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add github:KumarSashank/motiscope` と `/plugin install motiscope@motiscope` を実行する。続いて `/motiscope:doctor` で依存関係を確認し、`/motiscope:analyze animations/hero.mp4`、`/motiscope:recreate gsap` の順に実行する。

## 変更履歴

- 2026-12-25: 初回登録

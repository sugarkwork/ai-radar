---
name: "code-animation"
genre: "coding-agent"
url: "https://github.com/krisuuu2/code-animation-skill"
flags: ["unverified"]
risk_notes: "画質向上やレンダリング時間はREADMEでの作者の説明であり、独立した実測ではない。実用性と再現性は未確認。"
repo: "krisuuu2/code-animation-skill"
stars: 26
forks: 4
open_issues: 0
size_kb: 669
language: "JavaScript"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135767388540870895"]
fetched_at: "2026-12-23T19:12:49.077700+00:00"
---

# code-animation

## 出来ること

- Claude Codeにスタイル、主役、短いストーリーを指定し、Canvas 2D、WebGL、three.jsまたはBlender Pythonで全フレームをコード生成する短いアニメーションを作る。READMEには10種類のスタイルが挙げられ、Living Woodblock、Light Painting、Folk Art、Living Oil Paintはソース付きの例として記載されている。

## 目的・背景

- READMEによると、スキルは生成したフレームをClaudeに確認させ、弱い点を記録して修正する工程を繰り返す。画質に関する説明は作者によるもので、独立検証ではない。

## 依存関係

- Node 20以降、Google Chrome、ffmpegが必要。Blenderの6スタイルではBlenderも必要で、READMEは5.2でテストしたと記載している。グラフィックカードがあると処理に役立つとの説明もある。

## 実行条件

- READMEのインストール手順はリポジトリを `~/.claude/skills/code-animation` にcloneする方法。WindowsではGit Bashで同じコマンドを使う。インストール後、新しいClaude Codeセッションを開始する。ブラウザーでのレンダリングは数分、Blenderでは小型GPUで数時間かかることがあるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`Make a 5 second Claymation film of a snail that gets a surprise.` のようにスタイル、主役、短いストーリーを指定する。付属フィルムの例を試す場合は、`kit` をコピーして `npm install` を実行し、`node render.mjs folk_art --video` を実行する。出力例は `out/folk_art.mp4`。`woodblock`、`light_painting`、`oil_paint` も指定できる。

## 変更履歴

- 2026-12-23: 初回登録

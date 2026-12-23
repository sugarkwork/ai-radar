---
name: "genart"
genre: "prompt-design"
url: "https://github.com/camilleroux/genart-skill"
repo: "camilleroux/genart-skill"
flags: ["unverified"]
risk_notes: "READMEによると、同一マシンでの再現性などは検査できるが、異なるマシン間の決定性は証明できない。"
stars: 205
forks: 17
open_issues: 0
size_kb: 799
language: "unknown"
created: "2026-08-28"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/aifindr/status/2122813962437927054"]
fetched_at: "2026-12-23T07:46:52.760035+00:00"
---

# genart

## 出来ること

- Claude Codeに生成芸術の制作知識を提供する。ハッシュを用いた乱数の初期化、解像度変更、特性と希少度の設計、印刷・動画出力、プラットフォームごとの制作を支援する。READMEによると、検証時にはClaudeがプロジェクト内にPlaywrightの検証用コードを生成する。

## 目的・背景

- オンチェーン作品や画面展示向けの生成芸術制作を支援する。作者はAIを制作補助として位置付け、同一シードでの再現性と作品の特性の安定性を重視している。

## 依存関係

- Claude Code。配布物はMarkdownのみ。READMEに記載された検証・レンダリング用ハーネスにはPlaywrightとChromiumが必要。制作技術としてCanvas 2D、p5.js、three.js/WebGL、SVGを扱う。

## 実行条件

- Claude Codeのプラグインとして導入する。検証用コードは利用者のプロジェクト内に生成される。OSの対応条件はREADMEに明記されていない。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add camilleroux/genart-skill`、続いて `/plugin install genart@camilleroux-genart` を実行する。スケッチについて会話するか、`/genart` で呼び出す。検証用に必要ならプロジェクトで `npm i -D playwright && npx playwright install chromium` を実行する。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Female Portrait Prompt Director Skill"
genre: "prompt-design"
url: "https://github.com/liyue-aigc/female-portrait-director"
repo: "liyue-aigc/female-portrait-director"
license: "MIT"
stars: 1834
language: "unknown"
created: "2026-05-30"
updated: "2026-07-15"
forks: 232
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 28030
archived: false
flags: []
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2121252242884088244"]
fetched_at: "2026-12-11T18:22:23.859324+00:00"
---

# Female Portrait Prompt Director Skill

## 出来ること

- READMEは、指定した肖像のスタイルや場面などを、被写体・動作・服装・カメラ・照明を含む一貫した撮影場面のプロンプトへ展開すると説明している。指定条件の固定、スタイルルートの選択、モジュール分析、最終プロンプトとネガティブ制約の出力に対応すると記載。画像の直接生成は接続先で画像生成が利用できる場合に対応する。これらはREADMEの説明で、独立した性能評価ではない。

## 目的・背景

- 一般的なプロンプト集ではなく、短い入力を写真として具体化し、指定条件を保持して一貫した肖像生成向けプロンプトを作ることを目的としている。README記載。

## 依存関係

- ワンコマンド導入にはNode.jsが必要。直接画像生成には画像生成機能を提供する接続先が必要で、READMEはホストによって利用可否が異なると説明している。

## 実行条件

- README記載の導入方法は `npx skills add https://github.com/liyue-aigc/female-portrait-director/tree/main/skills/female-portrait-director -g`。新しいエージェントセッションで `$female-portrait-director` を使い、スタイル・場面・服装・ムード等を入力する。プロンプトだけを得る場合は、入力例から「generate an image directly」を外す。READMEはCodex、Claude Code、Cursor、GitHub Copilot、Gemini CLIを互換対象として挙げるが、現行CLIでのインストーラー検証と実行検証を区別し、Codex以外はパッケージ・仕様互換性の主張としている。

対応言語: README and help links are provided in English, Simplified Chinese, Japanese, and Korean. The documented prompt input examples are in English; functional support for natural-language input/output is unspecified.（出典: https://github.com/liyue-aigc/female-portrait-director）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsを用意し、README記載の `npx skills add https://github.com/liyue-aigc/female-portrait-director/tree/main/skills/female-portrait-director -g` を実行する。新しいエージェントセッションを開始し、`$female-portrait-director` を呼び出す。例として、スタイル、場面、服装、ムード、アスペクト比を入力する。画像を生成せずコピー可能なプロンプトだけが必要なら、入力から「generate an image directly」を省く。

## 変更履歴

- 2026-12-11: 初回登録

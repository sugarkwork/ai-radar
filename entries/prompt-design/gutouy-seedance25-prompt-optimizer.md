---
name: "Seedance 2.5 Prompt Optimizer"
genre: "prompt-design"
url: "https://github.com/gutouy/seedance25-prompt-optimizer"
repo: "gutouy/seedance25-prompt-optimizer"
license: "MIT"
stars: 7
language: "unknown"
created: "2026-08-10"
updated: "2026-08-10"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 85
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:20:10.533830+00:00"
---

# Seedance 2.5 Prompt Optimizer

## 出来ること

- READMEによると、簡単な動画アイデアからSeedance 2.5向けの詳細なプロンプトを作成する。主体・動作・状態・感情の視覚化、カメラ経路、音声の役割、素材の対応関係、長尺動画の段階と終了状態などを整理する設計。対応タスクとして通常の文生動画、複数素材参照、長尺動画、動画編集・延長、キーフレーム、Storyboard、白模の参照・再レンダリング、一鍵成片、動画間の転場を列挙している。これらはREADMEに記載された作者の説明であり、個別タスクでの効果を独立検証したものではない。

## 目的・背景

- 作者は、動画生成プロンプトで動作の実行可能性、カメラ指定、観察可能な感情、素材の役割、状態の連続性を明確にすることを目的としていると説明する。自動補完は低リスクの細部にとどめ、ブランド、重要な台詞、正確な字幕、人物の身元、製品パラメータなどを勝手に創作しない設計方針を掲げている。

## 依存関係

- READMEには外部ライブラリや実行時依存の明示がない。Codex・Claude CodeではAgent Skill、CursorではProject RuleまたはCommand、Dify・Coze等ではプラットフォーム用プロンプトとして利用する構成。

## 実行条件

- READMEの導入例では、Codexはリポジトリを`$HOME/.agents/skills/seedance25-prompt-optimizer`へ、Claude Codeは`$HOME/.claude/skills/seedance25-prompt-optimizer`へcloneする。Cursorは`platforms/cursor/.cursor`をプロジェクトルートへコピーし、Difyは`platforms/dify/system-prompt.md`、Cozeは`platforms/coze/agent-prompt.md`をAgent等の指示欄へコピーする。READMEはプラットフォーム別の入口を説明しているが、各プラットフォームの現在の仕様との互換性はこの資料だけでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するプラットフォームに対応するREADME記載の入口を配置し、入力したい動画アイデアとともに呼び出す。Codexでは`$seedance25-prompt-optimizer`、Claude Codeでは`/seedance25-prompt-optimizer`を使う例が示されている。Cursor・Dify・Coze・汎用Agentでは、それぞれのルールまたはシステムプロンプトを配置して利用する。

## 変更履歴

- 2026-12-28: 初回登録

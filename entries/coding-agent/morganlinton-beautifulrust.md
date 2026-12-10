---
name: "Beautiful Rust"
genre: "coding-agent"
url: "https://github.com/morganlinton/BeautifulRust"
repo: "morganlinton/BeautifulRust"
flags: ["unverified"]
risk_notes: "READMEにある評価結果（スキルあり29/30、なし24/30、およびClaude Codeのチェック通過率85%から94%への向上）は作者側の報告で、独立した再現・検証は確認していない。"
stars: 2271
forks: 110
open_issues: 10
size_kb: 3006
language: "Python"
created: "2026-10-23"
updated: "2026-11-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 31
commit_cadence: "monthly"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:43:09.407274+00:00"
---

# Beautiful Rust

## 出来ること

- READMEによると、Rustコードの作成・変更時に使う`rust-best-practices`、既存コードを優先度付きでレビューする`rust-review`、C/C++/Python/Go/JavaScriptからRustへの移植を支援する`rust-port`の3つのAgent Skillsと、CI向けClippy設定を提供する。対応エージェントとしてClaude Code、OpenAI Codex、GitHub Copilot、Cursor、Gemini CLIなどを挙げている。

## 目的・背景

- READMEは、Rustの慣用的で堅牢なコード作成やレビュー、移植を支援することを目的としている。ガイダンスの出典としてGoogle Rust Style Guide、Rust API Guidelines、Effective Rust、Rust Design Patterns、Microsoft Pragmatic Rust Guidelinesを挙げている。README掲載の評価値は作者側の報告であり、独立検証済みの性能値ではない。

## 依存関係

- READMEの汎用インストール手順は`npx skills add morganlinton/BeautifulRust`で、Node 22.20以降が必要と記載されている。ほかにClaude Code、GitHub CLI 2.90以降、Gemini CLI向けの手順、およびリポジトリをcloneしてスキルフォルダをコピーする手順がある。利用するエージェントごとの要件はREADME記載の各手順を参照。

## 実行条件

- READMEによると、各スキルは`skills/`以下にあり、対象エージェントのスキル配置先へインストールする。Claude Codeは`.agents/skills/`を読まないため、専用ディレクトリまたはプラグインを使う。スキル内のコード例はstable Rustでコンパイルでき、Clippy設定のlintは現行Clippyで確認したとREADMEは述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node 22.20以降を用意し、リポジトリのREADMEに記載されたコマンドを実行する：`npx skills add morganlinton/BeautifulRust`。ユーザー単位で導入する場合は`-g`、エージェントを指定する場合は`-a <agent>`を追加する。インストール手順と対応エージェントはREADME記載に基づく。

## 変更履歴

- 2026-12-10: 初回登録

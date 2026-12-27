---
name: "Material Design 3 Skill"
genre: "coding-agent"
url: "https://github.com/hamen/material-3-skill"
repo: "hamen/material-3-skill"
license: "MIT"
stars: 1685
language: "Shell"
created: "2026-04-09"
updated: "2026-07-15"
forks: 86
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1195
archived: false
flags: ["unverified"]
risk_notes: "README自身が内容を公開資料からまとめたベストエフォートの資料とし、Googleの仕様更新により古くなる可能性を記載している。Composeの正確なAPIやバージョンは公式Android資料で確認するよう案内。Webは保守モードで、M3 Expressiveに対応しないとの説明がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:28:54.320055+00:00"
---

# Material Design 3 Skill

## 出来ること

- Material Design 3 のトークン、コンポーネント、テーマ、レイアウト、アクセシビリティに沿ったUI実装をAIコーディングアシスタントに案内する。Composeを主対象とし、Flutterを副次的に扱い、Web（@material/web）は限定的な経路として説明する。READMEには30以上のコンポーネント案内と、Compose・Flutter・Webのコードを対象とする10カテゴリの準拠監査が記載されている。

## 目的・背景

- Material Design 3の公開資料やライブラリ資料をまとめ、SKILL.mdと参照ファイルとして提供する。READMEは、Googleの仕様更新に伴い内容が古くなる可能性があるベストエフォートの整理資料と説明している。

## 依存関係

- READMEに記載された推奨導入手順は `npx --yes skills add hamen/material-3-skill --skill material-3 -y`。Claude Code向けにはマーケットプレイス追加後にプラグインを導入する手順もある。各導入手順の実行確認や環境ごとの追加依存関係は、このREADME内容からは確認できない。

## 実行条件

- SKILL.mdファイルを読み込めるAIコーディングアシスタントが対象。プラットフォーム案内はJetpack Compose（主対象）、Flutter（副次的）、Web（限定的）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex、Claude Code、Cursor等では、リポジトリのREADMEが推奨する `npx --yes skills add hamen/material-3-skill --skill material-3 -y` を利用する。手動導入では `skills/material-3` を利用するアシスタントのskillsディレクトリへコピーまたはリンクする。利用例は `/material-3 component Create a login form with email and password fields`。

## 変更履歴

- 2026-12-27: 初回登録

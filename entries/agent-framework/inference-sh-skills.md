---
name: "Maku skills"
genre: "agent-framework"
url: "https://github.com/inference-sh/skills"
repo: "inference-sh/skills"
license: "unknown"
stars: 851
language: "Shell"
created: "2026-01-31"
updated: "2026-12-28"
forks: 116
open_issues: 6
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 22
size_kb: 1417
archived: false
flags: ["unverified"]
risk_notes: "READMEにはMITバッジの表示がある一方、取得済みリポジトリ情報ではライセンスを確認できないため、ライセンス条件は未確定。Maku CLIの利用にはログインが必要とREADMEに記載。各スキルの実用性・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:47:54.387241+00:00"
---

# Maku skills

## 出来ること

- READMEでは、Maku CLI経由で画像・動画生成、LLM呼び出し、Web検索などを行うエージェントスキル集として案内されている。個別スキルにAI画像生成、AI動画生成、LLM、Web検索、X/Twitter API、画像編集、動画補正、AI 3D生成などが挙げられている。

## 目的・背景

- Claude Codeプラグインまたは個別スキルとして導入し、Maku CLIのアプリ群をエージェントから利用するためのリポジトリ。

## 依存関係

- Maku CLI（`maku`）が必要。READMEのCLIセットアップ手順では `maku login` を実行する。

## 実行条件

- READMEにはClaude Codeプラグインとしての導入、`npx skills add` による一括・個別導入、手動コピーの方法が記載されている。CLI利用にはMakuへのログインが必要。OSや各スキル個別の実行条件はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `/plugin install inference-sh`、または `npx skills add inference-sh/skills` で導入する。Maku CLIをセットアップした後、`maku login` を実行する。

## 変更履歴

- 2026-12-29: 初回登録

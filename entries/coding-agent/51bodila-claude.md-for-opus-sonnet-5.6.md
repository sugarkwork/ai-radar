---
name: "CLAUDE.md for Opus 5.6 and Sonnet 5.6"
genre: "coding-agent"
url: "https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6"
repo: "51bodila/CLAUDE.md-for-Opus-Sonnet-5.6"
license: "MIT"
stars: 54
language: "unknown"
created: "2026-12-21"
updated: "2026-12-22"
forks: 5
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 922
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたAnthropicのモデル仕様、Claude Codeの必要バージョン、公式コマンドとの比較は、この添付資料だけでは独立確認していない。自動更新スキルは設定ファイル変更やファイル取得を行うため、導入前に内容を確認すること。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2135597517475873201"]
fetched_at: "2026-12-24T05:29:56.398428+00:00"
---

# CLAUDE.md for Opus 5.6 and Sonnet 5.6

## 出来ること

- READMEによると、Claude Codeで使うCLAUDE.mdのルール例、15個のスキル、AnthropicのOpus 5.6およびSonnet 5.6ガイドに由来すると説明されたプロンプトと参照リンクを提供する。スキルには既存ルールの整理、作業結果の確認、表データへのコードを使った回答などが含まれる。

## 目的・背景

- 作者は、古いモデル向けに書かれたCLAUDE.mdが多いとして、このリポジトリを5.6モデル向けの短いルール集とスキルとして提示している。READMEにはAnthropicのガイドを出典とする旨があるが、その対応関係や有効性は添付READMEだけでは独立確認していない。

## 依存関係

- READMEに記載された手動導入にはgitが必要。作者はAnthropic由来の5.6コマンドを使う条件としてClaude Code 2.1.354以降を挙げている。

## 実行条件

- READMEによると、スキルはClaude Codeの`~/.claude/skills`へ配置して使う。更新スキルはClaude Code起動時に日次確認を設定し、`~/.claude/settings.json`へ1行を追加する。`/fit-my-space`が生成するプロンプトはClaudeアプリの3D Buildsで使うと説明されている。これらの動作条件とモデル互換性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手動導入例：`git clone https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6.git`、`mkdir -p ~/.claude/skills`、`cp -r CLAUDE.md-for-Opus-Sonnet-5.6/skills/* ~/.claude/skills/`。同名スキルがある場合は上書きされるとREADMEにあるため、導入前に既存フォルダを確認する。READMEはClaude Codeへの一括導入メッセージも掲載し、ファイルを先に読み安全性を確認してから既存CLAUDE.mdを変更する手順を示している。

## 変更履歴

- 2026-12-24: 初回登録

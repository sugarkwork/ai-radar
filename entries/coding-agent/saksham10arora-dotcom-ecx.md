---
name: "ECX"
genre: "coding-agent"
url: "https://github.com/saksham10arora-dotcom/ecx"
repo: "saksham10arora-dotcom/ecx"
license: "MIT"
stars: 180
language: "Python"
created: "2026-10-28"
updated: "2026-12-24"
forks: 28
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17662
archived: false
flags: ["unverified"]
risk_notes: "機能や安全ガードの効果はREADMEに記された作者側の説明であり、独立した動作確認はしていない。README本文は提供された抜粋の範囲で確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136465740660101492"]
fetched_at: "2026-12-26T02:12:27.596359+00:00"
---

# ECX

## 出来ること

- READMEによると、Claude Code、Codex、Antigravity、OpenCode、Cursor / Grok Build、Copilot CLI、Cline、Ampで共有ノートフォルダーと`hot.md`を利用できる。エージェント間メール、MCPクライアントからのメモリ利用、Claude Codeのシェルコマンド実行前ガードも説明されている。デスクトップアプリには複数エージェントで草案とレビューを行うAgent Roomがある。これらはREADME記載の機能説明。

## 目的・背景

- コーディングエージェントを切り替えた際にコードベースの文脈が共有されない問題を、ローカルの共通メモリで扱うことを目的とする。READMEではノートはプレーンなMarkdownファイルとしてコンピューター上に保存されると説明されている。

## 依存関係

- READMEでは、スマート検索にqmdを利用し、初回の`qmd embed`で300 MB以上のモデルをダウンロードすると説明。Advanced検索はOllama経由でChromaDBとLightRAGを使い、画像・PDF検索はCLIPを任意で追加する。基本導入に必要な依存関係の全一覧は、提供されたREADME抜粋からは確認できない。

## 実行条件

- README記載ではPython 3.9以降。デスクトップアプリはMac、Windows、Linux向けで、MacはApple SiliconまたはIntel、Windowsは10/11、LinuxはAppImage形式が案内されている。端末からの導入にはGitとシェルで`install.sh`を実行する手順がある。利用には少なくとも1つのエージェントがインストール済みでサインインしている必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`/plugin install ecx --marketplace saksham10arora-dotcom/ecx`を実行し、その後`/ecx:setup`を使う手順がREADMEにある。Codexは`codex plugin marketplace add saksham10arora-dotcom/ecx`、続けて`codex plugin add ecx@ecx`を実行してセットアップを依頼する。端末導入ではリポジトリをcloneし、`./install.sh`を実行する。

## 変更履歴

- 2026-12-26: 初回登録

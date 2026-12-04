---
name: "BotKits"
genre: "prompt-design"
url: "https://github.com/botkitsdev/botkits"
repo: "botkitsdev/botkits"
license: "MIT"
stars: 11
language: "Python"
created: "2026-09-13"
updated: "2026-11-29"
forks: 3
open_issues: 0
commits_30d: 68
commit_cadence: "daily"
commits_90d: 82
size_kb: 7539
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/mintzdev/status/2119825945460678913"]
fetched_at: "2026-12-01T11:39:13.764738+00:00"
---

# BotKits

## 出来ること

- READMEによると、文章、デザイン、コード、MCPサーバー、SEO、広告、YouTubeの調査・計画、動画、画像などの作業向けに、エージェントが実行する手順をSKILL.md形式で提供します。全44スキルと2つのbot packを収録。

## 目的・背景

- 作者は、複数の公開資料に着想を得て各スキルを独自に書き直したと説明しています。READMEでは、参照元や元資料に足りなかった点、追加した内容を各スキル末尾に記載するとしています。

## 依存関係

- ローカルへの導入例はSkills CLI（npx skills add）。一部のbot・エンジニアリング系スキルは、記載どおり使うにはGrok Botのツールが必要とREADMEにあります。

## 実行条件

- SKILL.md形式に対応するエージェントで利用できます。READMEはClaude Code、Codex、Cursor、Gemini CLI、GitHub Copilot、Grok BuildについてCLIでの導入を試したと記載していますが、実行テストとは区別しています。他のエージェントでの動作は未確認です。利用場所や呼び出し方はエージェントによって異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLIで `npx skills add botkitsdev/botkits` を実行します。個別スキルなら `--skill <skill-name>` を指定し、利用可能な一覧は `npx skills add botkitsdev/botkits --list` で確認します。導入後はスキルフォルダをエージェントの対応ディレクトリに置き、対応していればフォルダ名を `/` または `@` で呼び出します。

## 変更履歴

- 2026-12-04: 初回登録

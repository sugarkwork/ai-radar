---
name: "GodotMaker"
genre: "agent-framework"
url: "https://github.com/RandallLiuXin/GodotMaker"
repo: "RandallLiuXin/GodotMaker"
license: "unknown"
stars: 570
language: "Python"
created: "2026-04-13"
updated: "2026-10-23"
forks: 51
open_issues: 27
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 24
size_kb: 74149
archived: false
flags: ["unverified"]
risk_notes: "READMEはフレームワークのライセンス表示をBUSL 1.1としていますが、提供された資料では具体的な利用条件を確認できません。README記載の小規模プロトタイプの実行時間は作者の説明で、独立した実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138062517637194172"]
fetched_at: "2026-12-30T17:48:07.335239+00:00"
---

# GodotMaker

## 出来ること

- READMEによると、ゲーム案からGDD.md、タスク、シーン、システム、アセット、受け入れ基準を組み立て、Godotで実装します。実装中にgdUnit4のユニットテストとゲームを操作するE2Eテストを作成し、ゲーム実行とスクリーンショット取得、GDDとの照合、問題の修正を行うと説明されています。生成物はソース、シーン、アセット、テスト、レポートを含むGodotプロジェクトです。現在の対象は2Dゲームです。

## 目的・背景

- 作者は、ゲーム案の初期検証を短時間で進め、実際に遊べるプロトタイプでアイデアの実現可能性や面白さを確かめる目的で制作したと説明しています。

## 依存関係

- README記載のツールはGodot 4.5以上、対応するCLIエージェントランタイム（Claude Code、Codex、OpenCode、Piのいずれか）、Node.js 22以上、Python 3.10以上、Git 2.30以上です。APIキーはプロジェクト設定でAPIプロバイダーを選択した場合に必要と説明されています。

## 実行条件

- Quick Startでは `npm install -g godotmaker-cli` の後に作業用ディレクトリを作り、`godotmaker-cli --agent claude-code` を実行する手順が示されています。Codex、OpenCode、Piも `--agent` で選択できます。READMEはCLI駆動の実行にCLIエージェントランタイムが必要で、デスクトップのチャットアプリだけでは足りないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上などREADME記載の必要ツールを用意します。
2. `npm install -g godotmaker-cli` を実行します。
3. 作業ディレクトリを作成して移動します。
4. `godotmaker-cli --agent claude-code` を実行し、ゲーム案を入力します。

## 変更履歴

- 2026-12-30: 初回登録

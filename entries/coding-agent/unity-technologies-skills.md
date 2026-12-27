---
name: "Unity Skills"
genre: "coding-agent"
url: "https://github.com/Unity-Technologies/skills"
repo: "Unity-Technologies/skills"
license: "unknown"
stars: 1435
language: "C#"
created: "2026-05-05"
updated: "2026-12-19"
forks: 85
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 31
size_kb: 2476
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるC#実行とPlay Mode検証の具体的な対応は、確認したREADMEには記載がない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2124753377187782814"]
fetched_at: "2026-12-27T09:01:31.731089+00:00"
---

# Unity Skills

## 出来ること

- Unityの作業で使う再利用可能なAIエージェントスキルを提供する。READMEでは、アプリ内課金の追加、ピクセルアートの表示問題、タイルパレット作成、Unity Editorのインストールなどを利用例として挙げている。多くのスキルはUnity CLIを通して開いているEditorを操作し、CLIはビルドやテストの実行にも使えると説明されている。

## 目的・背景

- Unityが保守し、自動公開しているスキル集。Claude Code、GitHub Copilot、Cursor、Clineなど複数のエージェントとの互換性をREADMEで案内している。Claude CodeまたはCodex向けには、同じスキルをまとめて配布する公式Unity pluginの利用を案内している。

## 依存関係

- READMEは、多くのスキルがUnity CLIを使用すると説明している。CLIは必要なタスクでエージェントが導入でき、Unity Hubが自動でインストールする場合もある。個々のスキルごとの依存関係はREADMEに記載されていない。

## 実行条件

- 対応エージェントの例としてClaude Code、GitHub Copilot、Cursor、Clineが記載されている。スキルの導入には `npx skills add Unity-Technologies/skills` を使う。Unity CLIを手動で設定する場合は、READMEが案内するCLIのセットアップ資料を参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応エージェントの環境で `npx skills add Unity-Technologies/skills` を実行して導入し、Unityプロジェクトで行いたい作業をエージェントに依頼する。Claude CodeまたはCodexでは、READMEが案内する公式Unity pluginを導入する方法もある。

## 変更履歴

- 2026-12-27: 初回登録

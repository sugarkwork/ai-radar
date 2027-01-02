---
name: "Devteam Multi-session Development Skill"
genre: "coding-agent"
url: "https://github.com/Antoniaiaiaiaia/devteam-multi-session-development-skill"
repo: "Antoniaiaiaiaia/devteam-multi-session-development-skill"
license: "MIT"
stars: 8
language: "Shell"
created: "2026-10-13"
updated: "2026-12-02"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 118
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/antoniayly/status/2130171350132400217"]
fetched_at: "2027-01-02T05:42:23.728501+00:00"
---

# Devteam Multi-session Development Skill

## 出来ること

- 複数のAIコーディングセッションを、プロジェクト全体を管理するroot agentと、単一モジュールを担当するagentに分けて運用する。READMEでは、担当範囲、レビューとマージ、進捗・判断待ちの管理、セッション間の作業依頼と報告を説明している。

## 目的・背景

- 並行するセッション間の編集衝突や、合意のない判断、重複した質問、進捗・決定事項の分散を抑えるためのフレームワークとして紹介されている。README記載の説明であり、効果の独立検証は示されていない。

## 依存関係

- READMEではClaude Codeのスキルとして提供され、`/devteam`コマンドで利用すると説明されている。

## 実行条件

- README記載の導入手順はGitでリポジトリをcloneし、`skills/devteam`を`~/.claude/skills/`へコピーする方法。生成・導入されるプロンプトやファイルは中国語と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従いリポジトリをcloneして`skills/devteam`を`~/.claude/skills/`へコピーする。Claude Codeで`/devteam init design frontend backend`を実行すると、例示されたモジュール構成で初期化する。続けて`/devteam root`でroot agentを設定し、別セッションでは`/devteam frontend`などで担当モジュールを指定する。

## 変更履歴

- 2027-01-02: 初回登録

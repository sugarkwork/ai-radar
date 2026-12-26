---
name: "Yuan"
genre: "coding-agent"
url: "https://github.com/shizhilya/yuan"
repo: "shizhilya/yuan"
license: "unknown"
stars: 228
language: "Python"
created: "2026-04-24"
updated: "2026-04-27"
forks: 36
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 146
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknown。READMEは基本機能を追加インストール不要と説明し、精密なチャート計算には任意のツールチェーンがあるとしているが、個別の依存関係や実行環境の詳細はREADME抜粋から確認できない。機能説明はREADME記載に基づき、独立した実機検証は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132914589386031405"]
fetched_at: "2026-12-26T09:14:12.944850+00:00"
---

# Yuan

## 出来ること

- READMEでは、出生日時・出生地・暦の種類・性別・相談テーマを一つの入力にまとめ、四柱推命、称骨、数秘術、西洋占星術、ヴェーダ占星術、紫微斗数の6方式を参照する統合リーディングスキルと説明されています。出力は入力確認、称骨歌、判定、仕事、財、対人関係、5年間の見通し、助言の順に構成されます。

## 目的・背景

- READMEは、複数方式を単に積み重ねるのではなく、統一した出生情報から利用可能な方式を使って最終結果を生成する設計と説明しています。占術を科学的根拠として扱わず、信頼できるチャート計算ができない場合に星や宮などを捏造しない方針も記載されています。これらはREADMEに記された設計・主張であり、独立した効果検証ではありません。

## 依存関係

- READMEによると、入力検証、結果の描画、構造制約は追加インストールなしで動作する設計です。精密なチャート計算にはreferences配下のスクリプトと依存関係を有効化できるとありますが、README抜粋では個別の依存パッケージは特定できません。

## 実行条件

- READMEはCodex、Claude Code、およびAgent Skills互換ランタイムを対象として挙げています。CodexとClaude Code向けのプロジェクト単位・ユーザー単位の配置例があります。基本機能は追加インストール不要との説明ですが、OSや各ランタイムの具体的なバージョン条件はREADME抜粋に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの配置例に従い、Codexでは`.agents/skills/yuan/`または`$HOME/.agents/skills/yuan/`、Claude Codeでは`.claude/skills/yuan/`または`~/.claude/skills/yuan/`に配置します。その後、対応環境でYuanスキルを呼び出し、出生日時、出生地、暦の種類、性別、相談テーマを入力します。

## 変更履歴

- 2026-12-26: 初回登録

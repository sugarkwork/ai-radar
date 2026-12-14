---
name: "AutoSkill"
genre: "agent-framework"
url: "https://github.com/ECNU-ICALK/AutoSkill"
repo: "ECNU-ICALK/AutoSkill"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはMITを示していますが、取得済みGitHubメタデータではライセンスがunknownです。ライセンス条件は確定できません。READMEは実行手順を詳細に示さず、個別コンポーネントのREADMEを案内しています。 GitHub APIでライセンスを確認できていません。"
stars: 638
forks: 64
open_issues: 4
size_kb: 287488
language: "Python"
created: "2026-02-04"
updated: "2026-05-10"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Shoumya23/status/2132011866390171784"]
fetched_at: "2026-12-14T20:37:52.778883+00:00"
---

# AutoSkill

## 出来ること

- READMEによると、AutoSkillはユーザーとの対話やエージェントの軌跡から再利用可能なSkillを抽出し、既存Skillを統合・更新してバージョン管理します。SkillはAgent Skill形式の`SKILL.md`として保存され、読み直しや手動編集が可能と説明されています。READMEはほかに、文書からのSkill抽出、OpenClaw連携、Skillの再生・評価・変更・昇格を行う構成要素を案内しています。これらの機能説明はREADMEの記載であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、実際のユーザーとのやりとりから長期的に使える能力を抽出・維持し、ユーザーのニーズに合わせてSkillを継続的に進化させることを目的として説明しています。完了済みの会話や軌跡をオフラインで取り込み、元の対話を再生せずに抽出できるとも記載されています。

## 依存関係

- 添付READMEには、依存パッケージや外部サービスの必要条件は記載されていません。

## 実行条件

- 添付READMEには具体的なOS、ランタイム、バージョン、設定値などの実行条件は記載されていません。個別コンポーネントのREADMEへの案内がありますが、その内容は今回の確認対象に含まれていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEにはインストールや実行の具体的な手順はありません。READMEのDocumentation Mapは、コア機能とオフライン抽出は`autoskill/README.md`、文書からの抽出は`AutoSkill4Doc/README.md`、OpenClaw連携は`AutoSkill4OpenClaw/README.md`、Skillの評価・進化は`SkillEvo/README.md`を参照先として示しています。

## 変更履歴

- 2026-12-14: 初回登録

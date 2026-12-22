---
name: "3DWorldBuilding.skill"
genre: "coding-agent"
url: "https://github.com/Newzil-git/3DWorldBuilding.skill"
repo: "Newzil-git/3DWorldBuilding.skill"
stars: 97
forks: 9
open_issues: 0
size_kb: 5276
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134235494091555201"]
fetched_at: "2026-12-21T23:07:42.563823+00:00"
---

# 3DWorldBuilding.skill

## 出来ること

- READMEによると、AIエージェントにBlenderで再利用可能なフォトリアリスティック3Dワールドの構築、確認、最適化、レンダリングを案内します。Workbench、EEVEE、Cyclesで段階的に検証し、モジュール化したアセットの再利用や、大規模なモデリング・有料レンダリング前の人間による承認を扱います。

## 目的・背景

- READMEでは、作者の許可を得て公開記事のワークフローを再利用可能なAIエージェントSkillに整理・実装したと説明しています。

## 依存関係

- READMEはBlender 4.0以降を推奨しています。スキルの導入にはskills CLI、またはリポジトリをエージェントのスキルディレクトリへ配置してSKILL.mdを登録する方法が記載されています。

## 実行条件

- READMEでは、ローカルのBlender環境、GPUアクセラレーション、空きストレージを確認し、小規模な保存・レンダリングテストから始める手順を案内しています。実際の環境での動作は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `npx skills add Newzil-git/3DWorldBuilding.skill --skill 3d-worldbuilding --agent <your-agent> --yes` を実行し、`<your-agent>` を `codex`、`claude-code`、`cursor`、`gemini-cli` などに置き換えます。導入後、エージェントに `$3d-worldbuilding` を指定します。README掲載の開始プロンプトは「Use 3DWorldBuilding.skill for this Blender project. First inspect the project, Blender installation, hardware, storage, and existing AGENTS.md. Read only the relevant prompt and workflow references. Propose a bounded plan with renderer and quality options, run a small test scene, and wait for approval before heavy modeling or paid rendering. Keep the .blend project editable and report measured scene health after each accepted stage.」です。

## 変更履歴

- 2026-12-22: 初回登録

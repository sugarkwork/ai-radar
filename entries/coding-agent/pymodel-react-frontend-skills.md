---
name: "React Frontend Skills"
genre: "coding-agent"
url: "https://github.com/PyModel/react-frontend-skills"
repo: "PyModel/react-frontend-skills"
license: "MIT"
stars: 65
language: "TypeScript"
created: "2026-06-20"
updated: "2026-12-23"
forks: 7
open_issues: 2
commits_30d: 82
commit_cadence: "daily"
commits_90d: 96
size_kb: 2644
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2125162708991619193"]
fetched_at: "2026-12-28T00:37:29.359676+00:00"
---

# React Frontend Skills

## 出来ること

- READMEによると、Reactエコシステム向けのAIエージェントスキルを18個収録。React、Next.js、TypeScript、Tailwind CSS、shadcn/ui、UI設計、テスト、データ処理、フォーム、ルーティング、プロジェクト構成などのルールを提供する。付属CLIのdetectは、プロジェクトの依存バージョンと各スキルの対象メジャーを照合し、監査対象リリースより古いマイナー版などを報告する。

## 目的・背景

- READMEでは、コーディングアシスタントがReact開発で利用する実践的なパターンを提供する目的として説明されている。各スキルはSKILL.mdと参照ルールファイルで構成され、必要なタスクに応じて読み込む形式。

## 依存関係

- READMEはスキル群をランタイム依存なしと説明している。導入例ではNode.jsのnpxとskills CLIを使用する。npm経由の導入ではパッケージを追加してからnpx skills experimental_syncを実行する。

## 実行条件

- README記載の一括導入コマンドは npx skills add PyModel/react-frontend-skills --all。Codexなどのエージェントを指定した導入例もある。スキルは主要なAIコーディングエージェント向けとされる。付属detect CLIはプロジェクトのpackage.json、インストール済み依存、またはnode_modulesがない場合のpackage-lock.jsonからバージョンを判定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドを実行する: npx skills add PyModel/react-frontend-skills --all。特定のスキルだけなら -s react,nextjs,tailwind を指定する。導入後、プロジェクトの対象ライブラリ版を照合するには npx -y @pymodel/react-frontend-skills detect を実行する。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "UnitySkills"
genre: "agent-framework"
url: "https://github.com/Besty0728/Unity-Skills"
repo: "Besty0728/Unity-Skills"
license: "MIT"
language: "C#"
created: "2026-01-18"
updated: "2026-12-26"
archived: false
stars: 2014
forks: 180
open_issues: 0
commits_30d: 97
commit_cadence: "daily"
commits_90d: 100
size_kb: 251480
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿の「873個のSkills」とREADMEの「71 REST Skills Toolkit」が食い違うため、README記載の71を採用。 投稿は873個のSkillsとする一方、READMEは71 REST Skills Toolkitと記載。本文ではREADMEで確認できた71に訂正する。READMEにある機能説明は作者の記述で、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2124753377187782814"]
fetched_at: "2026-12-27T09:01:57.873113+00:00"
---

# UnitySkills

## 出来ること

- READMEによると、Unity EditorをREST API経由で操作する71個のSkillsを提供。dryRun/planによる実行前のパラメータ検証・影響見積もり、Approval / Auto / Bypassの権限モード、JSONL監査ログ、タスク単位のworkflow_undo_task、失敗時にロールバックするバッチ操作を備えると作者は説明している。これらの効果はREADME記載の説明であり、独立検証済みではない。

## 目的・背景

- AIがUnity Editor上のシーン、Prefab、.metaファイルを操作する際の制御機構を提供するプロジェクト。READMEは、実行前のプレビュー、実行時の権限判定、実行後の監査、誤操作後の復元を主な設計点として挙げている。

## 依存関係

- READMEでは、ヘルスチェックや初期設定などに使うPython CLIを「Zero-dependency」と説明している。その他の依存関係は、提供されたREADME本文からは確認できない。

## 実行条件

- READMEの保守対象ベースラインはUnity 2022.3以降。将来の機能開発・回帰テスト・対応はUnity 2022.3以降およびUnity 6に重点を置くと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの抜粋には具体的な導入・起動手順が含まれていないため、ここでは記載しない。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Orchard"
genre: "model-serving"
url: "https://github.com/openai/orchard"
repo: "openai/orchard"
license: "unknown"
stars: 661
language: "Go"
created: "2023-01-05"
updated: "2026-12-24"
forks: 90
open_issues: 56
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 27
size_kb: 1859
archived: false
flags: ["unverified"]
risk_notes: "README記載のmacOS 15以降におけるLocal Network権限の注意と回避策は、READMEの説明に基づくもので、この候補の実機での動作確認は行っていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132338067264380980"]
fetched_at: "2026-12-26T22:19:23.905961+00:00"
---

# Orchard

## 出来ること

- Tart向けのオーケストレーションシステム。Apple Siliconの物理マシンでクラスタを作成し、複数のVMを管理できます。CLIまたは組み込みのREST APIサーバーからクラスタを操作できます。

## 目的・背景

- Apple Siliconの物理マシン群でTartのVMクラスタを作成・管理するためのシステムとしてREADMEに記載されています。

## 依存関係

- READMEはOrchardをTart向けと説明しています。個別の依存パッケージ一覧はREADMEに記載されていません。

## 実行条件

- READMEの注意書きではmacOS 15（Sequoia）以降を扱い、Orchard WorkerのホストでLocal Network権限のGUI確認が必要になる場合と、その回避策を説明しています。全ての対応OSやハードウェア要件はREADME抜粋からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカル開発モード: `brew install openai/tools/orchard` を実行し、続けて `orchard dev` を実行します。Controllerと単一のWorkerがローカルで起動します。詳細は公式クイックスタートを参照してください。

## 変更履歴

- 2026-12-26: 初回登録

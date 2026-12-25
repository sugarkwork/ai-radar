---
name: "SkillOpt"
genre: "agent-framework"
url: "https://github.com/microsoft/SkillOpt"
repo: "microsoft/SkillOpt"
flags: ["unverified"]
risk_notes: "READMEには依存パッケージの一覧や詳細な学習・評価コマンドが含まれていない。導入と再現手順はREADMEが案内する版付きドキュメントを参照する必要がある。性能値はREADME記載のプロジェクト報告で、独立実測ではない。"
stars: 20300
forks: 1918
open_issues: 129
size_kb: 26066
language: "Python"
created: "2026-05-08"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 89
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133241228452053374"]
fetched_at: "2026-12-25T19:30:29.981409+00:00"
---

# SkillOpt

## 出来ること

- スキル文書を、重みを変更せずに最適化する手法を提供する。READMEによると、別のoptimizer modelが採点済みロールアウトから単一のスキル文書への追加・削除・置換編集を作り、既定の論文形式の経路では、保留した検証データのスコアが厳密に改善した編集だけを採用する。READMEは、配備時に追加の推論時モデル呼び出しがないとも説明している。

## 目的・背景

- READMEは、手作業や一度きりの生成、制御の弱い自己改訂では、フィードバックに基づき初期状態から安定して改善するとは限らないという課題を挙げ、スキル文書自体を学習対象として扱う方法を説明している。プロジェクトの報告では、6ベンチマーク、7対象モデル、3実行ハーネスの52評価セルすべてで最良または同率最良だったとしている。これはREADME上の著者側の報告であり、独立に検証された結果ではない。

## 依存関係

- READMEの抜粋には依存パッケージ一覧の記載がない。

## 実行条件

- READMEのバッジにはPython 3.10以上とある。詳細な実行条件はREADMEからリンクされた版付きドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは初期リリースの導入例として `pip install skillopt` を案内している。データ準備、学習・評価コマンド、設定は版付きドキュメントを参照するようREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録

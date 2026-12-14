---
name: "GameRecon"
genre: "eval"
url: "https://github.com/learnmorezhan/GameRecon"
repo: "learnmorezhan/GameRecon"
license: "Apache-2.0"
stars: 10
language: "unknown"
created: "2026-12-04"
updated: "2026-12-04"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2104
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークハーネス、タスク一式、自己改善コードは整理・公開準備中で、現時点では利用できない。数値はREADMEに記載された著者側の研究報告であり、独立検証は未確認。READMEではApache-2.0で公開予定としているが、現時点のLICENSEファイル内容はこの資料から確認できない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Maxdkhye/status/2132098901939462318"]
fetched_at: "2026-12-14T12:32:12.147915+00:00"
---

# GameRecon

## 出来ること

- READMEによると、GameRecon-BenchはNative Web、Three.js、Godot 4の32ゲームを対象に、エージェントがソースコードを見ずに観察・操作してゲームを再構成するベンチマーク。評価はゲーム固有の意味木を用いてIntrinsic Logic（IL）とExternal Rendering（ER）を扱う。ReconEvolve-rsiは、モデルの重みを更新せずに再利用可能な探索・構築戦略と戦略生成方法を改善する枠組みとして説明されている。README記載の評価値は著者側の報告で、独立検証は未確認。

## 目的・背景

- ゲームの見た目だけでなく、操作に応じて変化する仕組みの再構成能力を評価・改善する研究。READMEは10種類のモデル・エージェント構成を32ゲームで評価し、連続的な空間制御と複数段階にわたる進行を共通の課題として報告している。

## 依存関係

- 公開READMEに実行可能なコードや依存関係の記載はない。ベンチマーク一式とReconEvolve-rsiのコードは公開準備中とされる。

## 実行条件

- README記載の実験では、対象エージェントが統一された操作・観察インターフェースを通じてゲームを調べ、60分の予算内でオフライン実行可能な複製を作成する。これは論文の実験条件であり、公開コードを動かす手順ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 現時点でREADMEに公開コードの導入・実行手順はない。ベンチマークハーネス、タスクパッケージ、自己改善コードは整理とパッケージ化の後に公開予定と記載されている。

## 変更履歴

- 2026-12-14: 初回登録

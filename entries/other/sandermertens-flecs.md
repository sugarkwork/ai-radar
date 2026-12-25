---
name: "Flecs"
genre: "other"
url: "https://github.com/SanderMertens/flecs"
repo: "SanderMertens/flecs"
license: "unknown"
stars: 8915
language: "C"
created: "2018-08-26"
updated: "2026-12-23"
forks: 649
open_issues: 72
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 261077
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Maxdkhye/status/2133216901128200562"]
fetched_at: "2026-12-25T21:25:25.164817+00:00"
---

# Flecs

## 出来ること

- C99 APIとC++17 APIでECSを実装できる。エンティティにコンポーネントを追加し、クエリに一致するエンティティへシステムを実行する。READMEには階層・prefab、エンティティ関係、リフレクションとJSON、統計、クエリ言語、複数CPUコア向けスケジューラ、Web UIなどの機能が挙げられている。

## 目的・背景

- ECSは、ゲーム内オブジェクトを識別するエンティティ、エンティティに追加するデータ型のコンポーネント、コンポーネントのクエリに一致する対象へ実行するシステムとして整理する設計。FlecsのREADMEは、ゲームやシミュレーションの構築・拡張に使うECSとして説明している。キャッシュ効率や大量エンティティ処理に関する記述はREADME上のプロジェクト説明であり、独立した性能測定ではない。

## 依存関係

- READMEはC99 APIを「zero dependency」と説明している。C++ APIはC++17を対象としている。

## 実行条件

- README記載のAPI条件はC99またはC++17。Emscriptenを使うと変更なしでブラウザ上で動作するとREADMEに記載されている。対応OSや個別コンパイラの条件の詳細は、今回確認したREADME抜粋からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのC++例では、`flecs::world`を作成し、`Position`と`Velocity`を引数に取るシステムを登録する。`ecs.entity().insert(...)`で初期値を持つエンティティを作成し、`while (ecs.progress()) { }`で進行させる。例のシステムは位置に速度を加算する。

## 変更履歴

- 2026-12-25: 初回登録

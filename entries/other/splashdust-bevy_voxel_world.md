---
name: "bevy_voxel_world"
genre: "other"
url: "https://github.com/splashdust/bevy_voxel_world"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 取得済みGitHub API情報のlicenseはApache-2.0だが、READMEのライセンスバッジはMIT/Apacheと表示している。適用ライセンスをREADME本文だけでは確定できない。 READMEのライセンスバッジはMIT/Apache-2.0と示す一方、取得済みGitHub API情報はApache-2.0。ライセンス表記に食い違いがあるため、適用条件はリポジトリのLICENSEで確認が必要。投稿文の編集差分を別ワールド・ネットワーク・セーブファイルへ移せるという説明は、提供されたREADME本文では確認できない。Bevyの対応バージョンや依存条件も、この本文からは確認できない。"
repo: "splashdust/bevy_voxel_world"
stars: 381
forks: 49
open_issues: 4
size_kb: 44280
language: "Rust"
created: "2023-10-29"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 15
commits_90d: 91
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123952032281190891"]
fetched_at: "2026-12-26T06:39:03.558728+00:00"
---

# bevy_voxel_world

## 出来ること

- Bevyでボクセル地形を生成・変更するプラグイン。READMEによると、マルチスレッドのメッシュ生成、チャンクの生成・破棄、テクスチャ割り当てに対応する。地形参照関数によるプロシージャル層と、set_voxelで変更してHashMapに保持する永続層があり、永続層がプロシージャル層を上書きする。材質ごとに上面・側面・下面のテクスチャインデックスを指定でき、独自マテリアルとシェーダー、透過材質、レイキャストにも対応する。

## 目的・背景

- プロシージャル生成を維持しつつ、意図的に変更したボクセルだけを永続層に保持する設計。READMEは、ワールドを無限に広げられ、保存が必要な情報を変更分に絞れると説明している。一方、生成層はスポーン済みチャンク向けにキャッシュされるため、スポーン距離が大きい場合はメモリを多く使う可能性があるとも記載している。

## 依存関係

- Bevyプラグインとして使う。README本文ではBevyの対応バージョンや依存クレートの一覧は確認できない。

## 実行条件

- READMEにはRustコードで設定構造体を実装し、VoxelWorldPlugin::with_configでプラグインを追加する例がある。例の実行コマンドとして `cargo run -r --example bombs` が示されている。対応OS、Rustツールチェーン、Bevyのバージョン要件は提供された本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Resourceを実装した設定構造体を作り、VoxelWorldConfigを実装する。2. 必要な設定値を上書きする。README例ではspawning_distanceを25に設定している。3. アプリに `.add_plugins(VoxelWorldPlugin::with_config(MyWorld))` を追加する。4. systemから `VoxelWorld<MyWorld>` を受け取り、`set_voxel` / `get_voxel` でボクセルを操作する。

## 変更履歴

- 2026-12-26: 初回登録

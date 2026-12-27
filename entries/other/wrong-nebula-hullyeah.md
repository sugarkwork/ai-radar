---
name: "Hullyeah"
genre: "other"
url: "https://github.com/wrong-nebula/hullyeah"
repo: "wrong-nebula/hullyeah"
license: "unknown"
stars: 169
language: "Rust"
created: "2026-12-03"
updated: "2026-12-21"
forks: 22
open_issues: 8
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 6488
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能や性能値は作者側の説明で、独立検証は確認できていません。ライセンスはリポジトリ情報でunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131388543713017940"]
fetched_at: "2026-12-27T16:38:42.582761+00:00"
---

# Hullyeah

## 出来ること

- READMEは、GLB・OBJ・STLなどのメッシュを処理し、watertight化、ポリゴン削減、UV展開、PBRテクスチャのベイク、衝突形状生成、慣性計算、MuJoCo MJCF・URDF・OpenUSD Physics形式への出力を挙げています。CLI、MCPサーバー、npm/WASMの提供も記載されています。これらはREADME上の作者説明です。

## 目的・背景

- READMEでは、スキャン・CADメッシュをゲーム、CAD、ロボティクス向けに整えるツールとして説明しています。Blenderなどを含む複数ツールの処理スタックを単一のRust/WASMバイナリで置き換えるという説明や性能比較もありますが、独立した検証結果としては確認していません。

## 依存関係

- READMEは「zero-dependency」「std only」と説明しています。外部依存の有無を独立に確認したものではありません。

## 実行条件

- READMEにはnative CLI/MCPとnpm/WASMが記載され、WASMの実行先としてNode.js、ブラウザー、Edge Workersが挙げられています。具体的なOS別要件や導入手順は、提供されたREADME本文の範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文の範囲では、インストールから実行までの一連の手順は確認できません。操作例として `quadrify(retopo=true, all_quads=true, quads=, size=)` と `uv_pack(angle=45, margin=0.01)` が記載されています。

## 変更履歴

- 2026-12-27: 初回登録

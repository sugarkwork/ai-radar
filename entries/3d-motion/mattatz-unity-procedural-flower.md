---
name: "unity-procedural-flower"
genre: "3d-motion"
url: "https://github.com/mattatz/unity-procedural-flower"
repo: "mattatz/unity-procedural-flower"
license: "MIT"
stars: 263
language: "C#"
created: "2017-01-29"
updated: "2017-01-30"
forks: 42
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13543
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138492845472260532"]
fetched_at: "2026-12-31T08:53:43.415961+00:00"
---

# unity-procedural-flower

## 出来ること

- Unity向けのプロシージャル花生成。花弁・葉の形状をPFShapeの制御点で編集でき、ProceduralFlowerのアニメーションと、PFCombineによるメッシュ結合に対応する。

## 目的・背景

- READMEは「Procedural flower generator for Unity」と説明し、植物のアルゴリズム資料として『The Algorithmic Beauty of Plants』をSourcesに挙げている。X投稿では、花弁の制御点による造形と開花アニメーションの参考例として紹介されている。

## 依存関係

- Unity向けリポジトリであることはREADMEに明記されている。必要なUnity版や追加パッケージはREADMEに記載されていない。

## 実行条件

- PFShapeの説明では、花弁と葉の形状に3つのPFShape（ScriptableObject）が必要。READMEにはUnityの対応版やOS要件の記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PFShape（ScriptableObject）を3つ用意する。
2. エディターで制御点を編集して花弁・葉の輪郭を設計する。
3. 必要なら `PFCombine.Combine(flower)` を呼び出し、返されたメッシュを `MeshFilter.sharedMesh` に設定する。

## 変更履歴

- 2026-12-31: 初回登録

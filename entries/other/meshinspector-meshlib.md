---
name: "MeshLib"
genre: "other"
url: "https://github.com/MeshInspector/MeshLib"
repo: "MeshInspector/MeshLib"
license: "unknown"
stars: 859
language: "C++"
created: "2021-12-30"
updated: "2026-12-20"
forks: 114
open_issues: 43
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 79901
archived: false
flags: ["unverified"]
risk_notes: "リポジトリAPIのライセンス値はunknown。利用条件は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/0xKense1/status/2134300535754805653"]
fetched_at: "2026-12-20T07:26:34.297773+00:00"
---

# MeshLib

## 出来ること

- 公式READMEは、メッシュ修復、ブーリアン演算、簡略化、リメッシュ、点群のメッシュ化などを機能として挙げている。ボクセル修復は穴や自己交差、非多様体エッジを処理すると説明し、表面を再サンプリングするため出力が入力より密になるとも記載している。投稿の「fast」は投稿者の評価であり、ここでは独立に検証していない。

## 目的・背景

- READMEはMeshLibを3Dデータの処理、修復、計測、最適化を行うSDKと説明している。C++コアとC、C#、Python、JavaScript、Rust、Java向けAPIを掲載している。

## 依存関係

- README掲載のPython導入コマンドは `pip install meshlib`。

## 実行条件

- READMEはWindows、macOS、Linux（Ubuntu/Debian、Fedora/RHEL）、WebAssemblyを対応プラットフォームとして挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython例では `meshlib.mrmeshpy` を読み込み、`loadMesh` でSTLを読み込む。`GeneralOffsetParameters` にボクセルサイズと穴の符号検出設定を指定し、`generalOffsetMesh` で修復して `saveMesh` で保存する。これは公式README掲載の手順で、実機での実行確認はしていない。

## 変更履歴

- 2026-12-20: 初回登録

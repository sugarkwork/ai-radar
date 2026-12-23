---
name: "trueform"
genre: "other"
url: "https://github.com/polydera/trueform"
repo: "polydera/trueform"
license: "unknown"
stars: 151
language: "C++"
created: "2026-01-19"
updated: "2026-12-01"
forks: 10
open_issues: 3
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 71
size_kb: 135798
archived: false
flags: ["unverified"]
risk_notes: "README掲載の性能比較は作者側の報告で、独立実測ではありません。提示されたREADME抜粋ではベンチマークの実行環境や測定条件を確認できません。licenseは取得済みのリポジトリ情報でunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135457850784965012"]
fetched_at: "2026-12-23T03:12:18.881138+00:00"
---

# trueform

## 出来ること

- 公式READMEでは、メッシュのブーリアン演算、空間クエリ、交差検出、メッシュ解析・修復、リメッシュ、スカラー場や等高線処理を提供すると説明されています。C++ APIの例として `tf::make_boolean` による演算、`tf::intersects` による交差判定、`tf::cleaned` によるメッシュ整理が掲載されています。PythonとTypeScriptのバインディングも案内されています。READMEのベンチマーク表には作者側の性能報告がありますが、ここでは独立実測として扱いません。

## 目的・背景

- READMEは、形状データとアルゴリズムを分けて組み合わせる幾何処理ライブラリとして紹介しています。データのコピーや変換を避けるビュー、再利用可能な空間木、トポロジーを主要な設計要素として挙げています。

## 依存関係

- READMEによると、C++17のヘッダーオンリーライブラリで、oneTBBに依存します。Conanの手順はTBBを自動処理し、CMake利用時はTBBのインストールが必要とされています。

## 実行条件

- READMEが明記するC++実行条件はC++17とoneTBBです。Pythonは `pip install trueform` 後に `import trueform as tf`、TypeScriptは `npm install @polydera/trueform` とする例が載っています。TypeScriptはブラウザーとNode.js向けとされています。対応OSや必要バージョンの詳細は提示されたREADME抜粋では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは `pip install trueform` の後、`import trueform as tf` として `tf.read_stl("model.stl")` でSTLを読み込む例があります。C++ではCMakeの `find_package(trueform REQUIRED CONFIG)` と `target_link_libraries(my_target PRIVATE tf::trueform)` を使う例が掲載されています。CMake利用時はTBBを事前に用意します。

## 変更履歴

- 2026-12-23: 初回登録

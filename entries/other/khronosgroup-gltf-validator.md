---
name: "glTF-Validator"
genre: "other"
url: "https://github.com/KhronosGroup/glTF-Validator"
repo: "KhronosGroup/glTF-Validator"
license: "Apache-2.0"
stars: 509
language: "Dart"
created: "2016-07-15"
updated: "2026-11-24"
forks: 95
open_issues: 59
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 4823
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Maxdkhye/status/2133436832318693702"]
fetched_at: "2026-12-25T09:45:23.701245+00:00"
---

# glTF-Validator

## 出来ること

- glTF 2.0仕様に対してアセットを検証し、見つかった問題とアセット統計を含むJSONレポートを出力する。JSON構文、GLB v2形式、アセット記述、内部参照、Data URI、バイナリバッファ、画像、READMEに列挙された拡張機能を検査する。

## 目的・背景

- glTFアセットの仕様上の問題を検出するためのツール。検証結果はJSONレポートに記録され、エラーが1件以上ある場合、CLIはゼロ以外の終了コードを返す。

## 依存関係

- ソースからビルドする場合はDart SDKが必要。READMEでは依存関係取得に dart pub get を案内している。

## 実行条件

- ホスト済みWeb版はブラウザ内で動作し、サーバー側処理なしとREADMEに記載されている。CLIは入力ファイルまたはディレクトリを受け取り、ディレクトリ入力では .gltf と .glb を再帰的に検証する。ソースからCLIをビルドする場合はDart SDKをインストールし、SDKのbinをPATHに追加する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザ版では glTF-Validator のホスト済みWebツールにアセットをドラッグ＆ドロップする。CLIでは gltf_validator <input> を実行する。通常は <asset_filename>.report.json にレポートが出力される。

## 変更履歴

- 2026-12-25: 初回登録

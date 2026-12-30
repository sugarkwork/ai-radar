---
name: "Prostor"
genre: "other"
url: "https://github.com/Kright/Prostor"
repo: "Kright/Prostor"
stars: 17
forks: 0
open_issues: 0
size_kb: 23532
language: "Scala"
created: "2026-12-27"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138043132109279577"]
fetched_at: "2026-12-30T19:07:52.180615+00:00"
---

# Prostor

## 出来ること

- 公式READMEによると、glTFモデルの描画、物理ベースの空と雲、霧、影、反射、煙、広大なワールドの領域読み込みに対応します。独自のマテリアルやシェーダーを実行中に変更でき、MCP経由で実行中のシーンを調べたり画像を取得したりできます。ウィンドウなしでPNGへ描画する手順も記載されています。READMEは物理、ゲーム全体の機能、glTFのスキンとアニメーションなどには対応しないと説明しています。

## 目的・背景

- ゲームそのものを提供するエンジンではなく、Scala 3のプログラムから呼び出すJVM向けグラフィックスライブラリです。READMEは、エージェントを使ったゲームやアプリの作成を想定用途として挙げています。

## 依存関係

- READMEに記載された導入例はsbtを使い、Sonatype Central Snapshotsリゾルバーから `me.kright %% prostor-engine % 0.1.0-SNAPSHOT` を取得します。エンジンがネイティブライブラリを含むとREADMEにあります。

## 実行条件

- README記載の条件はJDK 25、Scala 3.9以上、sbt、Vulkan 1.3対応ドライバーです。対象OSはLinuxまたはWindowsで、Steam Deckも挙げられています。macOS、ブラウザー、スマートフォンは対象外と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトの `build.sbt` にScala 3.9.0、Sonatype Central Snapshotsリゾルバー、`me.kright %% prostor-engine % 0.1.0-SNAPSHOT` を設定し、README記載のJVMオプションを付けて実行します。ウィンドウなしのPNG出力例は `sbt "run --headless 60 --png hello.png"` です。リポジトリ内のサンプルを試す場合は `sbt islands/run` と記載されています。

## 変更履歴

- 2026-12-30: 初回登録

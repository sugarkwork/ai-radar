---
name: "WorldEdit"
genre: "other"
url: "https://github.com/EngineHub/WorldEdit"
repo: "EngineHub/WorldEdit"
license: "unknown"
stars: 3553
language: "Java"
created: "2010-09-28"
updated: "2026-11-30"
forks: 977
open_issues: 171
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 28
size_kb: 31492
archived: false
flags: ["unverified"]
risk_notes: "投稿の「griefingを修正」は公式READMEにも記載があるが、実環境での有効性は独立検証していない。利用版の条件は配布ページで確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/dextune/status/2120886834821730627"]
fetched_at: "2026-12-07T17:40:25.299797+00:00"
---

# WorldEdit

## 出来ること

- Minecraft内で動作するマップエディター。選択範囲、schematics、コピー＆ペースト、ブラシ、スクリプトを使える。公式READMEは、クリエイティブ、シングルプレイヤーのサバイバル、サーバーでの利用と、サーバー上の破壊やミスの修正用途を挙げている。

## 目的・背景

- Minecraftマップの編集や、サーバー上の破壊・ミスの修正に使うツールとして案内されている。

## 依存関係

- 実行依存関係の詳細はREADMEに記載なし。

## 実行条件

- Minecraft Java Editionが必要。公式READMEに記載された互換環境はNeoForge、Fabric、Bukkit、Spigot、Paper、Sponge。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用者向けには、公式READMEが案内するModまたはプラグイン配布ページからWorldEditを入手する。ソースから開発用に起動する場合は、ソースを取得し、Java 25以上をインストール（JDK 25以外では初回実行時にGradleがJDK 25をダウンロードすると記載）、リポジトリのディレクトリでOSに応じて `./gradlew :worldedit-fabric:runClient`（macOS/Linux）、`gradlew :worldedit-fabric:runClient`（Windows コマンドプロンプト）、または `.\gradlew :worldedit-fabric:runClient`（Windows PowerShell）を実行する。READMEでは成功時にMinecraftが起動し、シングルプレイヤーのワールドを作成できるとしている。

## 変更履歴

- 2026-12-07: 初回登録

---
name: "Valkyrien Skies 2"
genre: "other"
url: "https://github.com/ValkyrienSkies/Valkyrien-Skies-2"
repo: "ValkyrienSkies/Valkyrien-Skies-2"
license: "LGPL-3.0"
stars: 405
language: "Java"
created: "2021-01-22"
updated: "2026-12-19"
forks: 210
open_issues: 377
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 9982
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明や手順は掲載内容の根拠として記録したもので、独立した実機検証はしていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/dextune/status/2122019297551913049"]
fetched_at: "2026-12-19T16:22:41.608256+00:00"
---

# Valkyrien Skies 2

## 出来ること

- READMEは、Valkyrien SkiesをMinecraft向けの物理Modとして紹介し、衝突、相互作用、互換性、パフォーマンス、物理演算を特徴として挙げています。これはREADMEの説明であり、独立した性能・互換性の検証結果ではありません。

## 目的・背景

- Minecraftの物理シミュレーションを提供するModです。READMEには、他のModからValkyrien Skiesを利用するためのGradle設定例も掲載されています。

## 依存関係

- Forge開発環境ではKotlinForForgeが必要で、具体的なバージョンは`gradle.properties`にあるとREADMEに記載されています。Modへの組み込み例では、Valkyrien SkiesのMavenリポジトリと`org.valkyrienskies`の依存関係を追加し、VSCoreのAPI・internal・utilも指定しています。

## 実行条件

- READMEの開発手順はIntelliJとJava 17を使用し、リポジトリをサブモジュール込みでcloneしてGradleプロジェクトを同期するものです。Forge開発環境での追加条件としてKotlinForForgeが挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 他のModに組み込む場合、Gradleの`repositories`に`https://maven.valkyrienskies.org`を追加し、README掲載の`modApi`とVSCore依存関係を設定します。`-//loader//`は利用するModローダー名に置き換え、マルチローダーのCommonプラットフォームでは`-common`を使うと説明されています。バージョン値はこのリポジトリの`gradle.properties`を参照します。

## 変更履歴

- 2026-12-19: 初回登録

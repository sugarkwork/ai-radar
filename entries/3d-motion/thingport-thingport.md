---
name: "Thingport"
genre: "3d-motion"
url: "https://github.com/Thingport/Thingport"
repo: "Thingport/Thingport"
license: "AGPL-3.0"
stars: 379
language: "TypeScript"
created: "2026-09-06"
updated: "2026-12-31"
forks: 39
open_issues: 21
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 742241
archived: false
flags: ["unverified"]
risk_notes: "添付READMEの抜粋がDocker Compose節の途中で終わっているため、依存関係・実行条件・最短手順の詳細や、投稿にある具体的な対応サイト数、3MF処理、対象ファイル形式別チェックは確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138753627615592860"]
fetched_at: "2027-01-01T03:54:01.237491+00:00"
---

# Thingport

## 出来ること

- 公式READMEは、Thingportをセルフホスト型の3Dモデルライブラリと説明し、複数のプロバイダーからの取り込み、コレクションの同期、ブックマークの自動取り込みを挙げている。また、モデルの説明改善や分類を行うAI機能、プロンプトまたは手動で部品を設計できるCAD Studio、印刷品質チェック、OpenSCAD対応、家庭内共有、Thingportインスタンス間の接続を記載している。投稿にある「25サイト」「3MFをスライサー向けに開く」「STL・OBJ・STEPの検査」は添付READMEでは確認できない。

## 目的・背景

- モデルやブックマークが複数のサイトや場所に分散し、作者による更新やサイト停止で手元のコレクションを失う問題に対し、モデルを一か所に集めて管理する目的をREADMEは説明している。READMEの記述では、コレクションをオフラインでも利用できるようにすることも意図されている。

## 依存関係

- READMEの掲載されたDocker Compose例では、PostgreSQL 16 Alpine、FlareSolverr、ThingportのGHCRイメージをサービスとして指定している。添付READMEが途中で終わっているため、完全な依存関係は確認できない。

## 実行条件

- READMEはDocker Composeによる起動方法を掲載し、DockerホストやNASで動作すると説明している。Unraid、TrueNAS SCALE、Synology、CasaOS向けのガイドへのリンクもある。抜粋に具体的なハードウェア要件や対応OSの詳細はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のDocker Compose手順では、Thingport用フォルダーを作成し、Composeファイルを置いて、GHCRの事前ビルド済みイメージで実行する。ローカルビルドやgit cloneは不要と説明されている。添付本文はCompose例の途中までのため、完全なファイル内容や起動コマンドはここでは確認できない。

## 変更履歴

- 2027-01-01: 初回登録

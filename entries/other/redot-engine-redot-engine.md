---
name: "Redot Engine"
genre: "other"
url: "https://github.com/Redot-Engine/redot-engine"
repo: "Redot-Engine/redot-engine"
license: "MIT"
stars: 6221
language: "C++"
created: "2017-10-13"
updated: "2026-12-18"
forks: 364
open_issues: 81
commits_30d: 25
commit_cadence: "daily"
commits_90d: 100
size_kb: 1549793
archived: false
flags: ["unverified"]
risk_notes: "MCPのセットアップ手順本文は添付READMEに含まれていません。Nix以外のビルド依存関係や詳細な実行条件も、このREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122668323645051067"]
fetched_at: "2026-12-22T23:55:47.935381+00:00"
---

# Redot Engine

## 出来ること

- 公式READMEによると、Redotは単一のインターフェースで2Dおよび3Dゲームを作成できるクロスプラットフォームのゲームエンジンです。Linux、macOS、Windows、Android、iOS、Web、コンソール向けのエクスポートに対応すると説明されています。エディター内からクラスリファレンスを参照でき、MCPによるAI連携をサポートすると記載されています。

## 目的・背景

- READMEでは、RedotはMITライセンスの無料・オープンソースのGodotフォークで、2024年9月にフォークされ、独立したコミュニティ主導の開発を掲げていると説明されています。

## 依存関係

- READMEのNix手順では、Nixパッケージマネージャーを利用するとビルド依存関係を自動でインストールすると説明されています。Nix以外の依存関係は添付READMEから確認できません。

## 実行条件

- READMEにあるNixでの起動方法は、Nixパッケージマネージャーがインストール済みの環境で `nix run .` を実行するものです。エディターの公式バイナリはRedot公式サイトおよびGitHubページから入手できると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Nixパッケージマネージャーを用意し、リポジトリ内で `nix run .` を実行します。READMEによると、バイナリが存在しない場合は必要なビルド依存関係を導入してRedotをビルドします。

## 変更履歴

- 2026-12-23: 初回登録

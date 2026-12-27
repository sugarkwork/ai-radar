---
name: "StemStudio"
genre: "other"
url: "https://github.com/Stem-Studio/Engine"
repo: "Stem-Studio/Engine"
license: "MIT"
stars: 217
language: "TypeScript"
created: "2026-05-20"
updated: "2026-08-09"
forks: 34
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 186287
archived: false
flags: ["unverified"]
risk_notes: "READMEには投稿抜粋の「同一プロジェクト形式で編集と実行」「AI NPCを含むBehavior」「群衆処理」など一部の主張を直接確認できる記載がない。投稿本文の残りも未提供のため、これらの詳細は未確認。READMEはWebGPU必須と記載する一方、ブラウザー別の機能対応も説明している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137096151597998573"]
fetched_at: "2026-12-27T16:24:34.926518+00:00"
---

# StemStudio

## 出来ること

- Three.jsベースの3Dシーン編集、JavaScript Behaviorの作成と実行、Behavior上のECS層（Lambdas）、剛体・ジョイント・レイキャストを扱う物理、ローカルマルチプレイに対応するとREADMEに記載。Monacoエディター、AI copilot（BYOK）、プロジェクトの静的サイト出力機能も記載されている。

## 目的・背景

- ブラウザー上で3Dゲームを作成・スクリプト記述・プレイするためのオープンソース環境として説明されている。プロジェクトはIndexedDBまたは選択したフォルダーに保存できるとREADMEに記載。

## 依存関係

- README記載の開発環境要件はBun 1.0以上、Go 1.21以上、Node.js 20以上。READMEではThree.js、Ammo.js/Rapier、Colyseus、Monacoも機能の構成要素として挙げている。

## 実行条件

- READMEのQuick startはリポジトリ取得後、サブモジュール初期化、`bun install`、`bun run dev`を実行する手順。WebGPUが必須。Chromium系ブラウザーではFile System Access APIを含む機能、FirefoxとSafariではIndexedDBストレージが案内されている。WindowsはWSL2推奨で、ネイティブ環境はadvanced/unsupportedと説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Bun 1.0以上、Go 1.21以上、Node.js 20以上を用意し、READMEのQuick startに従ってリポジトリを取得、サブモジュールを初期化、依存関係をインストールして`bun run dev`を起動する。AI機能を使う場合は`.env.example`を基に利用するプロバイダーのAPIキーを設定する。

## 変更履歴

- 2026-12-27: 初回登録

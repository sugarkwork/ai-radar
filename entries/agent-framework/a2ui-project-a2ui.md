---
name: "A2UI"
genre: "agent-framework"
url: "https://github.com/a2ui-project/a2ui"
repo: "a2ui-project/a2ui"
license: "Apache-2.0"
stars: 20264
language: "TypeScript"
created: "2025-09-24"
updated: "2026-12-24"
forks: 1605
open_issues: 576
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 486480
archived: false
flags: ["unverified"]
risk_notes: "README本文はパッケージ一覧の途中で入力が終わっているため、各パッケージの詳細な対応条件・依存関係・実行条件は確認できていない。READMEが述べるセキュリティ境界や性能上の特性は独立検証ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:52:32.248500+00:00"
---

# A2UI

## 出来ること

- エージェントとアプリ間で、UIの構造とデータをA2UIプロトコルのメッセージとして送受信し、エージェントが生成したUIをホストアプリのフレームワークに対応するレンダラーで表示する。READMEは、ストリーミング、スキーマに基づく検証、Web・Flutter・SwiftUI・Jetpack Compose等のレンダリング先を説明している。

## 目的・背景

- エージェントがテキストに加えて、ユーザーの状況に応じたUIをアプリ上に提示するための仕組み。READMEによると、UIを実行コードではなくデータで表現し、アプリ開発者が許可したコンポーネントを組み合わせる設計としている。

## 依存関係

- READMEはPythonおよびTypeScriptのSDK・レンダラー等のパッケージを掲載している。個々のパッケージの依存関係は、入力されたREADMEの範囲では確認できない。

## 実行条件

- READMEはQuickstartでバックエンドとフロントエンドを含むアプリを作成できると案内し、ComposerとTheaterはインストール不要でブラウザーから利用できるとしている。ローカル実行に必要なOS、バージョン、依存条件は入力されたREADMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、エンドツーエンドの導入にはQuickstart、インストールせずにUI用JSONを作るにはA2UI Composer、既成のストリーミング例を確認するにはA2UI Theaterを利用する。

## 変更履歴

- 2026-12-24: 初回登録

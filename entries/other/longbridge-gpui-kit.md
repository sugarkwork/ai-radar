---
name: "GPUI Kit"
genre: "other"
url: "https://github.com/longbridge/gpui-kit"
repo: "longbridge/gpui-kit"
license: "unknown"
stars: 23052
language: "Rust"
created: "2024-06-13"
updated: "2026-12-16"
forks: 1444
open_issues: 49
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 47890
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済みのリポジトリ情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2132996750042448090"]
fetched_at: "2026-12-16T14:41:16.760085+00:00"
---

# GPUI Kit

## 出来ること

- READMEによると、RustとGPUIを基盤に、75以上の文書化されたUIコンポーネントとプリミティブ、WebAssembly対応、AccessKitによるアクセシビリティ、ヘッドレスウィンドウでのUI統合テスト、任意のJavaScript拡張ランタイムを提供する。macOS、Windows、Linux向けに同じRustコードベースからアプリを出荷できると説明されている。READMEはLongbridge Proでの利用も述べている。

## 目的・背景

- READMEでは、再利用可能な動作・状態・基盤の上に、UIシステムとアプリ向けのデータ・レイアウト・編集機能を組み合わせたRustデスクトップアプリ向けフレームワークと説明している。

## 依存関係

- READMEの利用例はRustの`gpui-kit`クレートを依存関係に追加する構成。既定ではGPUI、`gpui-base`、`gpui-component`、既定のアイコンセットが含まれる。JavaScript拡張ホストには`gpui-shell`を別途追加する。

## 実行条件

- READMEはmacOS、Windows、Linux向けのRustアプリ、および`wasm32-unknown-unknown`でのWebAssembly実行を説明している。個別のOSバージョンやビルドツールの要件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustプロジェクトの`Cargo.toml`に以下を追加する。
```toml
[dependencies]
gpui-kit = "1"
```
基本例では`gpui_kit`からコンポーネントとGPUI関連の項目をimportし、`Render`を実装してUIを組み立てる。

## 変更履歴

- 2026-12-16: 初回登録

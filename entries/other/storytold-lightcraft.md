---
name: "LightCraft"
genre: "other"
url: "https://github.com/storytold/lightcraft"
repo: "storytold/lightcraft"
license: "Apache-2.0"
stars: 17322
language: "Rust"
created: "2026-09-30"
updated: "2026-12-27"
forks: 6413
open_issues: 1701
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 144571
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べるMCP経由の操作例（露出・ホワイトバランス調整、プレビュー確認後の一括書き出し）は、提示されたREADME本文の確認範囲では個別手順や再現条件を確認できていない。実用性・再現性は未確認。READMEのライセンス表示は「MIT OR Apache-2.0」だが、取得済みのAPI計測値はApache-2.0としているため、適用条件はリポジトリのLICENSEで確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2131513104450392223"]
fetched_at: "2026-12-27T14:39:41.019819+00:00"
---

# LightCraft

## 出来ること

- 写真ライブラリと非破壊RAW現像を行うアプリ。READMEは露出、コントラスト、ハイライト、シャドウ、ホワイトバランス、カラー調整、トーンカーブ、マスク、書き出し等の機能を説明している。MCPを通じてAIエージェントから操作可能とREADMEに記載。

## 目的・背景

- READMEは「Your photos. Your pixels. Your machine.」を掲げ、写真ライブラリとRAW現像を単一のネイティブアプリで提供するプロジェクトと説明している。

## 依存関係

- READMEの確認範囲では、アプリ本体の依存関係を網羅した記載は確認できない。デスクトップのObject/Describeマスクには別途インストールするSAM 3モデルを使う旨の記載がある。

## 実行条件

- READMEにはmacOS・Windows・Linuxのネイティブアプリと、WebAssemblyによるブラウザー実行の記載がある。投稿者はMCP経由の操作例を述べているが、提示されたREADME本文の確認範囲ではMCP接続の具体的な設定条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの確認できた範囲に具体的な導入手順は含まれていない。投稿者は、エージェントから露出とホワイトバランスを調整し、プレビューを描画して結果を確認した後に一括書き出しする使い方を紹介している。この手順の実用性・再現性は未確認。

## 変更履歴

- 2026-12-27: 初回登録

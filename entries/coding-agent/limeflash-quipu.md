---
name: "Quipu"
genre: "coding-agent"
url: "https://github.com/limeflash/quipu"
repo: "limeflash/quipu"
license: "Apache-2.0"
stars: 9
language: "Rust"
created: "2026-12-09"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3386
archived: false
flags: ["unverified"]
risk_notes: "投稿はMistral VibeとGoogle Antigravityへの対応を述べていますが、READMEの機能説明では両方が挙げられる一方、冒頭の要約はClaude Code、Codex、OpenCode、Mistral Vibeのみを列挙しています。投稿にある「純Rust標準ライブラリのみ」はREADMEでは記憶コアについての説明であり、HTTPSにはシステムのcurlを使うと記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137505274558644319"]
fetched_at: "2026-12-28T15:15:01.592783+00:00"
---

# Quipu

## 出来ること

- 会話のプロンプト、ツール呼び出し、ターン終了をフック経由で記録し、選択したモデルで判断・不具合原因・設定・要約などの記録に整理できます。新しいセッションには短い記憶ブロックを渡し、その後はMCPツールで検索します。検索はID完全一致、全単語、いずれかの単語、trigramの順に試し、ヒットした検索段階を表示します。記録はS3互換バケットまたは共有フォルダーを通じて端末間で同期し、READMEはOS標準の暗号機能で暗号化すると説明しています。READMEにはClaude Code、Codex、OpenCode、Mistral Vibe、Google Antigravity向けのインストール操作も記載されています。

## 目的・背景

- コーディングエージェントのセッションをまたいで、判断、教訓、修正、設定などを記憶し、後続セッションで参照できるようにするツールです。READMEは、会話のみを保持してモデルを呼ばない設定も選択肢として挙げています。

## 依存関係

- READMEによると、記憶コアの保存、索引、全文検索、JSON、MCPサーバー、ローカルWebページ用HTTPサーバーはRust標準ライブラリで実装され、HTTPSにはシステムのcurlを使用します。暗号化はmacOSのCommonCrypto、WindowsのBCrypt (CNG) をextern経由で呼び出すと記載されています。

## 実行条件

- READMEのバッジと機能説明ではmacOSとWindowsを対象としています。単一のRustバイナリとして配布され、ローカルUIは `quipu ui` で開くと説明されています。ビルドに必要なRustの詳細バージョンや全実行条件は、提供されたREADME本文からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順概要: リリースページからQuipuを入手し、`quipu ui` を実行してローカルページを開きます。Settingsで対象エージェントのInstallを押すと、フック、MCPサーバー、エージェント指示文への追記を設定し、既存内容のバックアップを作成すると説明されています。ここでは実行・導入の確認は行っていません。

## 変更履歴

- 2026-12-28: 初回登録

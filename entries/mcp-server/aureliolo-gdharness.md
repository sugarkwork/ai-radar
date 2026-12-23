---
name: "gdharness"
genre: "mcp-server"
url: "https://github.com/Aureliolo/gdharness"
repo: "Aureliolo/gdharness"
license: "MIT"
flags: ["unverified"]
risk_notes: "Godot 4.7未満と4.8より新しい版はREADMEでテスト対象外とされています。"
stars: 120
forks: 18
open_issues: 1
size_kb: 118068
language: "TypeScript"
created: "2026-09-08"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Maxdkhye/status/2135366172900257984"]
fetched_at: "2026-12-23T01:30:26.311422+00:00"
---

# gdharness

## 出来ること

- 公式READMEによると、Claude Code、Codex、CursorなどのAIコーディングエージェントからGodotゲームを操作・テスト・デバッグできます。画面上の文字からボタンを探してクリックする、キー入力や待機を行う、画面を撮影して表示テキストを読む、ブレークポイントで停止して変数を確認する、エラーのファイル・行・バックトレースを取得する、gdUnit4のテストを複数エンジンで実行する、シーンやスクリプト等を編集する機能が記載されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- 実行中のゲーム画面や状態をエージェントが確認できるようにし、操作・状態確認・エラー調査・テストを通じて変更結果を調べるためのGodot MCPサーバーと説明されています。

## 依存関係

- README記載の要件はGodot 4.7または4.8、Node.js 22以上です。Bun 1.4でも実行できるとされています。

## 実行条件

- READMEでは、Godot 4.7および4.8を要件として挙げ、4.7未満と4.8より新しい版はテストしていないとしています。CIでGodot 4.8をWindows・Linux・macOS、4.7をWindowsで検証したとの記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの操作例では、`editor_run`でGodotプロジェクトを起動し、`runtime_inspect`でボタンを表示文字から検索、`runtime_input`でクリック、再度`runtime_inspect`で画面内のテキストを確認し、`editor_output`でエラーと警告を取得します。例の対象パスは`C:/games/shop`です。READMEはnpmまたは署名済みアーカイブからの導入を案内していますが、導入手順の詳細はリンク先の公式ドキュメントに委ねています。

## 変更履歴

- 2026-12-23: 初回登録

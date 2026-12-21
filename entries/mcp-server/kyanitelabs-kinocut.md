---
name: "Kinocut"
genre: "mcp-server"
url: "https://github.com/KyaniteLabs/kinocut"
repo: "KyaniteLabs/kinocut"
license: "Apache-2.0"
language: "Python"
stars: 320
forks: 68
created: "2026-03-21"
updated: "2026-12-19"
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 38517
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134758992291475919"]
fetched_at: "2026-12-21T03:22:36.090011+00:00"
---

# Kinocut

## 出来ること

- 公式READMEは、Kinocutをローカルで動く動画編集MCPサーバー、Pythonクライアント、`kino` CLIとして説明しています。動画のトリミング、結合、字幕付け、リサイズ、変換、音声処理、品質確認などの操作をエージェントから利用できます。編集内容を確認してから実行する計画機能も案内されています。これらはREADMEに記載された機能であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEによると、エージェントに編集用の型付きツールを提供し、FFmpeg実行前の検査や出力先の制御、編集結果の確認に使える構造化結果を返す設計です。READMEは黒画面、無音、ラウドネスなどの品質ゲートと、依頼・実行内容を記録するVideo Receiptも説明しています。

## 依存関係

- FFmpegが必要で、READMEではPATHに設定するよう案内しています。字幕生成と音声メモの文字起こしには任意のローカル文字起こし依存関係が必要です。Claude Desktop拡張のローカルビルドにはNodeとFFmpegも必要と記載されています。

## 実行条件

- README記載のパッケージ導入例は`kinocut==2.4.0`で、Python 3.11以上と表示されています。MCPクライアントのJSON設定例では`uvx --from kinocut==2.4.0 kino --mcp`を指定します。インストール後に`kino doctor`で利用可能な機能と不足要件を確認する手順もあります。MCP経由で渡すパスは絶対パスが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. FFmpegをインストールしてPATHに設定します。
2. Claude Codeでは`claude mcp add kinocut -- uvx --from kinocut==2.4.0 kino --mcp`を実行します。ほかの対応MCPクライアントではREADMEのJSON設定例を登録します。
3. パッケージを直接入れる場合は`pip install kinocut==2.4.0`の後に`kino doctor`を実行します。
4. エージェントに編集内容を伝え、提示された計画や出力を確認します。CLIでは`kino direct "make it punchier" -i in.mp4 -o out.mp4`で計画を確認でき、実行には`--apply`を付けます。

## 変更履歴

- 2026-12-21: 初回登録

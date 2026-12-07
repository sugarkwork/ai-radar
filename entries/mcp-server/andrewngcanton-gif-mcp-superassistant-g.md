---
name: "MCP SuperAssistant G"
genre: "mcp-server"
url: "https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G"
repo: "andrewngcanton-gif/MCP-SuperAssistant-G"
license: "GPL-3.0"
stars: 563
language: "TypeScript"
created: "2026-11-25"
updated: "2026-12-07"
forks: 61
open_issues: 1
commits_30d: 75
commit_cadence: "daily"
commits_90d: 75
size_kb: 4123
archived: false
flags: ["unverified"]
risk_notes: "README上で説明されている機能・効果は作者の記述であり、独立した実機検証は確認していない。WebCodex利用時はWebCodex DesktopまたはサービスとRunnerの起動、ログイン、対象プロジェクトの追加が前提とREADMEに記載。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/777iiikk/status/2129460665521705418"]
fetched_at: "2026-12-07T06:40:39.832955+00:00"
---

# MCP SuperAssistant G

## 出来ること

- 公式READMEによると、Geminiウェブ版またはGoogle AI StudioとMCPサーバーを接続するChrome拡張。MCPサーバーのツール呼び出しをウェブ上のAIとの会話に組み込み、作者は複数回のツール利用を通じた読み取り・編集・ビルド・テストの一連の作業に対応すると説明している。WebCodexを接続すると、ローカルプロジェクトのファイル読み取り・検索・編集やターミナルコマンド実行をMCPツールとして利用できるとREADMEに記載。Compactによるツール説明の簡略化と、任意のRTKによるコマンド出力圧縮も説明されている。これらの効果はREADMEに記載された作者の説明。

## 目的・背景

- 作者は、Google AI Studioの無料枠または既存のGeminiウェブ版サブスクリプションを利用して、別途APIを購入せずにMCP経由でローカルプロジェクトを扱うことを目的として掲げている。利用料金やアカウント条件の詳細はこのREADME抜粋では確認できない。

## 依存関係

- Chrome拡張。Releaseの事前ビルドZIPを使う場合、Gitやpnpmは不要とREADMEに記載。ローカルProxyをnpxで起動する構成ではNode.jsが必要。stdioツールまたは複数MCPサービスをまとめる場合、READMEはMCP SuperAssistant Proxyを案内している。WebCodex連携ではWebCodex Desktopまたはサービス、Runnerが前提。

## 実行条件

- README記載のRelease ZIP導入手順は、ZIPを固定フォルダーへ展開し、Chromeの chrome://extensions/ で開発者モードを有効化して、manifest.json を含む展開先を読み込む。既にGeminiまたはAI Studioを開いていた場合はページを更新する。既存のMCPサービスがある場合は拡張の接続設定に接続種別とアドレスを指定する。ローカルstdioツールをProxy経由で接続する手順として、mcp-config.jsonを用意し、そのディレクトリで npx -y @srbhptl39/mcp-superassistant-proxy@0.1.9 --config ./mcp-config.json --outputTransport sse --port 3006 を実行、拡張側でSSEを選び接続する方法が示されている。WebCodex連携では先にサービスとRunnerを起動し、ログイン、対象プロジェクトの追加、Runnerが接続済みであることを確認するとREADMEに記載。

対応言語: 拡張UIは簡体字中国語と英語の二言語。AIへ送るツール説明は英語とREADMEに記載。AIの文章生成・ツール利用における自然言語の対応範囲はREADMEからは確認できない。（出典: https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G）
日本語対応: 拡張UIは簡体字中国語と英語と説明されており、日本語UI対応はREADMEで確認できない。AIの日本語入出力対応は不明。（出典: https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G）

## 最短手順

- 1. 公式GitHub Releasesから最新のChrome ZIPを取得し、固定フォルダーへ展開する。2. Chromeで chrome://extensions/ を開き、開発者モードを有効にして「読み込まれていない拡張機能を読み込む」から manifest.json があるフォルダーを選ぶ。3. GeminiまたはGoogle AI Studioを開き、拡張のMCPサイドパネルでMCPサーバーの接続を設定する。4. MCPメニューからInstructionsを挿入し、まず読み取り専用の依頼を送って、生成されたツールカードを手動実行して確認する。接続先にローカルstdioツールを使う場合は、README記載のProxy起動コマンドとSSE設定が必要。

## 変更履歴

- 2026-12-07: 初回登録

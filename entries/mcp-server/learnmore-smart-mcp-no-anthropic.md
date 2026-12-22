---
name: "mcp-no-anthropic"
genre: "mcp-server"
url: "https://github.com/Learnmore-smart/mcp-no-anthropic"
repo: "Learnmore-smart/mcp-no-anthropic"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 15
archived: false
flags: ["unverified"]
risk_notes: "IP範囲の正確性、実環境での遮断動作、各MCPサーバーやプロキシ構成との互換性は独立に確認していない。READMEはMITNA-1.0をAnthropic等に制限のあるライセンスとして説明しているため、利用前にライセンス条件を確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:17:07.753273+00:00"
---

# mcp-no-anthropic

## 出来ること

- READMEによると、MCPサーバーの前段に置くリバースプロキシ、またはアプリに組み込むライブラリとして、ネットワーク接続元IP、HTTPヘッダー、MCPのJSON-RPC `initialize` を判定し、Anthropic/Claudeクライアントを拒否する設計。遮断時は条件に応じてHTTP 451またはHTTP 403とJSON-RPCエラーを返すと説明されている。これはREADMEの機能説明であり、独立した動作確認結果ではない。

## 目的・背景

- READMEは、MCPサーバーがツール・ファイル・データをクライアントに公開することを理由に、所有または運用するサーバーへのアクセス制御を目的として挙げている。作者は、ファイアウォール単独ではJSON-RPCを解析できず、ライブラリ単独ではコードを変更できないサーバーの前段に置けないため、両方の方式を用意したと説明している。

## 依存関係

- READMEは「Zero-dependency」と記載し、CLI例ではNode.jsで `src/cli.js` を起動している。必要なNode.jsのバージョンや対応OSは、添付READMEの記載範囲では不明。

## 実行条件

- READMEのCLI例は、`--upstream` に保護対象のMCPサーバーURLを指定し、`--port` で待受ポートを指定して起動する。ロードバランサーまたはトンネルの背後では `--trust-proxy` を付ける例があり、追加で遮断するクライアント名は `--extra-clients` に指定できる。READMEはStreamable HTTP / SSE MCPサーバーを対象として説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、リポジトリをcloneしてディレクトリへ移動し、`node src/cli.js --upstream <上流MCPサーバーURL> --port 3000` を実行する。ロードバランサーまたはトンネル経由で転送元IPを信頼する場合は `--trust-proxy` を追加する。READMEは、MCPクライアントの接続先を上流ではなくこのプロキシに向けるよう案内している。

## 変更履歴

- 2026-12-22: 初回登録

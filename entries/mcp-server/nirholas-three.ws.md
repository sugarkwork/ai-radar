---
name: "three.ws"
genre: "mcp-server"
url: "https://github.com/nirholas/three.ws"
repo: "nirholas/three.ws"
license: "Apache-2.0"
stars: 304
language: "JavaScript"
created: "2026-01-08"
updated: "2026-12-08"
forks: 85
open_issues: 19
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3051948
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・無料枠・対応クライアントは提供者の説明で、独立した動作確認はしていない。READMEではモデル生成・リギングに無料アカウントが必要とされる。投稿記載の「16 tools」はREADMEの「21 tools」と一致しないため、ツール数はREADMEに基づき21とした。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/dextune/status/2129999380279112114"]
fetched_at: "2026-12-08T13:40:19.842901+00:00"
---

# three.ws

## 出来ること

- ブラウザー上で動作する3D AIエージェント基盤。READMEによるとForgeはテキスト・画像・スケッチから3Dモデルを生成し、GLBの読み込みやリギング済みアバター、talking personasにも対応する。MCPサーバーはモデル生成やリギング等のツールを提供すると説明されている。

## 目的・背景

- AIエージェントに3Dアバターを持たせ、LLMの脳と組み合わせて埋め込み利用するためのオープンソース基盤として紹介されている。機能や利用条件はREADMEに記載された提供者の説明。

## 依存関係

- MCPクライアントから利用する場合は、HTTP接続に対応したクライアントが必要。モデル生成やリギングにはthree.wsの無料アカウント（OAuthサインインまたはAPIキー）が必要とREADMEに記載。

## 実行条件

- READMEにはClaude Code、Claude Desktop、Cursor、VS Code、Codex、Gemini CLI、OpenCodeでの利用例がある。MCP接続先は https://three.ws/api/mcp-studio。アセット検索はアカウント不要、モデル生成・リギングはアカウントが必要とされる。

対応言語: READMEとREADME翻訳は英語、中国語（簡体字）、日本語、韓国語、スペイン語、ポルトガル語（ブラジル）、ヒンディー語、ロシア語。これらは文書の言語であり、生成機能の対応言語はREADME抜粋から確認できない。（出典: https://github.com/nirholas/three.ws）
日本語対応: 日本語のREADME翻訳がある。3D生成機能が日本語入力に対応するかはREADME抜粋から確認できない。（出典: https://github.com/nirholas/three.ws）

## 最短手順

- 任意のMCPクライアントでサーバーURL `https://three.ws/api/mcp-studio` を追加する。例としてCodexでは `~/.codex/config.toml` に `[mcp_servers.three-ws-studio]` と `url = "https://three.ws/api/mcp-studio"` を設定する。Claude Codeでは `claude mcp add --transport http three-ws-studio https://three.ws/api/mcp-studio` を実行する。モデル生成・リギングには無料アカウントでのサインインまたはAPIキー設定が必要とREADMEに記載されている。

## 変更履歴

- 2026-12-08: 初回登録

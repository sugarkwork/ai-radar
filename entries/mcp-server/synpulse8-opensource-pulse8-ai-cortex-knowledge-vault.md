---
name: "PULSE8.ai Cortex"
genre: "mcp-server"
url: "https://github.com/synpulse8-opensource/pulse8-ai-cortex-knowledge-vault"
repo: "synpulse8-opensource/pulse8-ai-cortex-knowledge-vault"
license: "Apache-2.0"
stars: 16
language: "Python"
created: "2026-04-24"
updated: "2026-07-27"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1256
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのgit cloneで指定されたリポジトリ名と、続くcdのディレクトリ名が異なる。標準のclone先名に合わせて手順を補正した。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2133995461191008520"]
fetched_at: "2026-12-23T12:49:00.458862+00:00"
---

# PULSE8.ai Cortex

## 出来ること

- READMEによると、Markdownの知識保管庫をMCP経由で公開し、エージェントによる検索・読み書き・リンク作成を支援する。型付き知識グラフ、全文・ハイブリッド検索、MarkItDownを利用したファイル変換を説明している。REST APIも提供するとされる。

## 目的・背景

- LLM Wikiの考え方に着想を得た、セッションをまたいで知識を蓄積するための保管庫。MarkdownとGitを使い、人間とAIエージェントの共同利用を想定する。

## 依存関係

- READMEではDockerが必要。LLMによる記事間の相互参照にはOpenRouter APIキーを任意で使用する。ファイル変換にはキー不要と説明されている。

## 実行条件

- 標準構成ではCortexが8420番、QMDが3100番ポートを使用する。macOS向けのネイティブQMDモードと外部QMDを利用するモードも記載されている。Windows固有の起動条件は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを git clone https://github.com/synpulse8-opensource/pulse8-ai-cortex-knowledge-vault.git で取得し、取得先ディレクトリに移動する。READMEの例の cd cortex-knowledge-vault は通常のclone先名と異なるため、実際の取得先名を確認する。./scripts/start.sh で起動し、MCPクライアントを接続する。接続先の完全な記載は添付資料で省略されている。停止は ./scripts/stop.sh。

## 変更履歴

- 2026-12-23: 初回登録

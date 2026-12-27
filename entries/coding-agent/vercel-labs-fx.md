---
name: "fx"
genre: "coding-agent"
url: "https://github.com/vercel-labs/fx"
repo: "vercel-labs/fx"
license: "Apache-2.0"
stars: 4428
language: "Zig"
created: "2026-08-11"
updated: "2026-12-27"
forks: 523
open_issues: 576
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 348495
archived: false
flags: ["unverified"]
risk_notes: "READMEは実験段階でリスクを承知の上で使用するよう明記している。WebAssemblyビルドも実験段階。インストール後の実機動作は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/kelvin2070156/status/2131228737337176354"]
fetched_at: "2026-12-27T20:56:30.132939+00:00"
---

# fx

## 出来ること

- Zig製のネイティブバイナリとして動くコーディングエージェントCLI。ファイルの検索・読み取り・編集、シェルコマンド実行、Web検索とURL読み込み、サブエージェントへの作業委任をREADMEが案内している。`fx ask`でスクリプトやCIから単発依頼を送り、`--json`で構造化出力を得られる。ACPクライアントからstdio経由で接続でき、JavaScriptアプリはlibfxを使ってエージェントコアやターミナルを組み込める。Skills、MCPサーバー、プロジェクトの`AGENTS.md`にも対応するとREADMEに記載。

## 目的・背景

- 会話を端末のスクロール領域に出力する、Unixシェルに近い利用感を掲げる。スクリプト、エディター、JavaScriptアプリへの組み込みと拡張を想定している。

## 依存関係

- READMEはfx本体をZig製のネイティブバイナリと説明し、別ランタイムのインストールは不要としている。モデル利用には、READMEに列挙されたVercel AI Gateway、Google AI UltraまたはGemini APIキー、ChatGPTまたはGrokのサブスクリプション、あるいはOllama・OpenRouterなどのOpenAI互換Chat Completionsエンドポイントを利用できる。各プロバイダーの個別条件はREADME抜粋からは確認できない。

## 実行条件

- README記載の対応OSはmacOSとLinux、アーキテクチャはx86_64とarm64。インストーラーは`~/.local/bin`に配置する。モデル接続には選択したプロバイダーのログインまたはAPIキー等が必要になる場合がある。実機での動作確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`curl -fsSL https://fx.sh/setup.sh | bash`でインストールし、`fx login`またはプロバイダー名を指定した`fx login`でモデル接続を設定してから、プロジェクト内で`fx`を起動する流れ。スクリプトからは`fx ask "依頼内容"`、JSON出力が必要なら`fx ask --json "依頼内容"`を使う。コマンドはREADME記載のものをそのまま掲載しており、実行はしていない。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "CartCut"
genre: "coding-agent"
url: "https://github.com/cartesiancs/cartcut"
repo: "cartesiancs/cartcut"
license: "MIT"
stars: 847
language: "TypeScript"
created: "2022-08-26"
updated: "2026-12-09"
forks: 80
open_issues: 8
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 100
size_kb: 194785
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEのインストール手順に「chmod -R 777 bin」がある。bin配下へ全ユーザーの読み書き・実行権限を付与する指示。 READMEはbinフォルダへchmod -R 777を実行するよう案内している。全ユーザーに読み書き・実行権限を与える設定のため、実行時の権限条件としてそのまま推奨せず、利用者が環境に応じて確認する必要がある。アプリの実用性や手順の再現性は独立検証していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2139070953711886376"]
fetched_at: "2027-01-01T22:22:45.546748+00:00"
---

# CartCut

## 出来ること

- 公式READMEによると、CartCutはカット編集、音声ミキシング、レイヤー編集、アニメーション、キーフレーム、字幕、エフェクト、トランジションなどを備える動画編集ソフト。MCPでライブのタイムラインを公開し、Claude Codeなどのエージェントから字幕追加、クリップのトリミングや配置変更、モーション、トランジション、エフェクトの編集を行えると説明されている。

## 目的・背景

- READMEでは、モーション効果と柔軟な編集を目的とし、従来のトラック方式とは異なるレイヤー方式で個別素材に複数の効果を適用できると説明している。これらはプロジェクト作者による機能・効果の説明であり、独立した評価ではない。

## 依存関係

- ローカル実行・ビルドにはnpm依存関係と、対象環境用のffmpegおよびffprobeバイナリが必要とREADMEに記載されている。MCP連携にはCartCutのMCP tokenとMCPクライアントが必要。

## 実行条件

- READMEはクロスプラットフォーム対応を掲げ、ローカルビルド用にApple Silicon macOS、Intel macOS、Windows x64向けのffmpeg/ffprobe配置例を示している。macOSではネイティブバイナリを使うよう案内している。具体的なOSバージョンや必要スペックはREADMEの提示範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CartCutを開き、右下の⚡アイコンから接続コマンドを取得する。Claude CodeではREADME記載のプラグイン追加・インストール手順を使い、表示されたMCP tokenを求められたときに入力する。ほかのMCPクライアントでは公式MCPブリッジの `npx -y @cartesiancs/cartcut-mcp` を実行して接続する。スキルCLI経由でスキルだけを入れる場合は、⚡パネルの `claude mcp add` コマンドも実行する。

## 変更履歴

- 2027-01-01: 初回登録

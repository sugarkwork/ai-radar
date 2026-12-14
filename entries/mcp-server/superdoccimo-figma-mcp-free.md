---
name: "figma-mcp-free"
genre: "mcp-server"
url: "https://github.com/superdoccimo/figma-mcp-free"
repo: "superdoccimo/figma-mcp-free"
license: "MIT"
stars: 67
language: "TypeScript"
created: "2025-09-15"
updated: "2026-11-10"
forks: 10
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 544
archived: false
flags: ["unverified"]
risk_notes: "投稿者はローカルプラグインブリッジについて、リリース前に実際のFigma Desktopでのスモークテストが必要と述べています。READMEでも開発用ワークフローとされています。実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/dextune/status/2121551215549149695"]
fetched_at: "2026-12-14T18:39:31.465453+00:00"
---

# figma-mcp-free

## 出来ること

- 公式READMEによると、Figma REST APIまたはFigma Desktopのローカル開発プラグインブリッジから選択範囲などを読み取り、選択内容を調査してReact、Vue、Svelte、HTML向けのスターターコードを生成できます。REST経由ではファイル、ノード、コンポーネント、トークンを扱い、ローカルブリッジは明示的な操作で現在の選択を取り込みます。READMEは両経路ともFigmaへの書き込みを行わないと説明しています。

## 目的・背景

- READMEでは、Figma REST APIの制限がエンドポイント、シート、プラン、リソースの場所によって異なることを背景に、ノード読み込みの一括化、同時リクエストの統合、短時間のメモリキャッシュ、リクエスト予算などを挙げています。ローカルプラグインブリッジは、選択範囲をREST APIの利用枠を消費せずに取り込む手段として説明されています。

## 依存関係

- READMEの手順ではpnpmで依存関係をインストールします。ローカルプラグインブリッジにはFigma Desktopと開発プラグインの作成が必要です。REST経路ではFigma PATが必要とされています。

## 実行条件

- READMEのオフライン例はNode.jsとpnpmを使ってビルドし、サンプルJSONからコードを生成します。REST経路の利用にはFigmaのPATと対象ファイルへのアクセスが必要です。ローカルブリッジの利用にはFigma Desktop、開発プラグイン、ローカルサーバーの起動、および選択範囲の明示的なキャプチャが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのローカルブリッジ手順は、(1) `pnpm --filter figma-mcp-free bridge -- serve` でローカルサーバーを起動、(2) Figma Desktopで開発プラグインを作成してプラグインIDを取得、(3) `node plugins/local-bridge/create-manifest.mjs <FIGMA_GENERATED_PLUGIN_ID> [BRIDGE_PORT]` でマニフェストを作成して開発プラグインとして読み込み、(4) プラグインUIにループバックURLとペアリングトークンを入力し、ノードを選択して「Capture & Send」を押す、(5) CLIの`inspect`または`generate`でスナップショットを利用する、という流れです。READMEでは、選択範囲が変わっただけでは送信されないと説明しています。

## 変更履歴

- 2026-12-14: 初回登録

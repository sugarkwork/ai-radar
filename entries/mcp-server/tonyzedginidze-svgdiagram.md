---
name: "svgdiagram"
genre: "mcp-server"
url: "https://github.com/tonyzedginidze/svgdiagram"
repo: "tonyzedginidze/svgdiagram"
license: "unknown"
stars: 316
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-24"
forks: 21
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 17880
archived: false
flags: ["unverified"]
risk_notes: "READMEはAGPL-3.0と「Free Outputs」を掲げているが、LICENSE本文が提示されていないため、出力物の商用利用条件や帰属要否は確認できていない。投稿にあるPNG・PDF出力とMCPツール数も、確認できたREADME本文では裏付けられていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2133846673583378890"]
fetched_at: "2026-12-24T05:48:41.410300+00:00"
---

# svgdiagram

## 出来ること

- READMEによると、1,073種類のSVG図テンプレートをJSONからローカルで描画する。テンプレートは27カテゴリに分類され、レイアウトコードがフォント計測を使って配置し、フォントを埋め込んだSVGを生成する。スタイル、明暗表示、カラーパレット、透明背景を設定できると説明されている。

## 目的・背景

- READMEでは、生のSVGやMermaid図のレイアウト調整をエージェントに任せる代わりに、エージェントがテンプレートを選んでJSONを作り、決定的なレイアウト処理で図を描画する方式を紹介している。品質や効果についてはREADMEの説明であり、独立した実測結果は確認していない。

## 依存関係

- READMEに示された実行環境はNode.js 20.6以降またはBun。インストール例ではnpmを使い、リモート依存関係を取得する場合の許可フラグにも言及している。

## 実行条件

- READMEは、ローカルCLI、stdio MCPサーバー、Agent Skill、JavaScript SDKを案内し、実行時のAPIキー、ブラウザー、ネットワーク呼び出しは不要と説明している。対応言語タグはen、zh-Hans、de、es、fr、pt-BR、ja。入力文は元の言語のまま使用できると記載されている。

対応言語: カタログ・例・内蔵ラベル等の言語タグとしてen、zh-Hans、de、es、fr、pt-BR、jaをサポート。入力文は元の言語のままと説明されている。（出典: https://github.com/tonyzedginidze/svgdiagram）
日本語対応: 日本語タグ`ja`をサポート。日本語ラベルが漢字のみの場合は`ja`を指定するようREADMEに記載。（出典: https://github.com/tonyzedginidze/svgdiagram）

## 最短手順

- READMEの例では、まずGitHubリリースのtarballをnpmでインストールし、`npx svgdiagram-ai search "流程图" --language zh-Hans`で検索する。続いて`npx svgdiagram-ai design swot-quadrant-letter-badges-bullets --language zh-Hans --example > brightside.json`で例のパラメーターを取得し、`npx svgdiagram-ai render swot-quadrant-letter-badges-bullets --language zh-Hans --parameters brightside.json --out brightside.svg`でSVGを出力する。

## 変更履歴

- 2026-12-24: 初回登録

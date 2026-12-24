---
name: "Pixel Smoke MCP"
genre: "mcp-server"
url: "https://github.com/littledungeons/pixel-smoke-mcp"
repo: "littledungeons/pixel-smoke-mcp"
license: "MIT"
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 43
archived: false
flags: ["unverified"]
risk_notes: "Claude Desktop向け配布について、READMEは「アプリ内では未テスト」と記載。その他の実機での動作・再現性も独立確認していない。"
stars: 6
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2135918386810929354"]
fetched_at: "2026-12-24T09:29:35.269344+00:00"
---

# Pixel Smoke MCP

## 出来ること

- MCPツール `make_pixel_effect` で、煙・炎・爆発のピクセルアート用スプライトシートを作成し、透明背景のPNGと、指定時にはアニメーションGIFを保存する。エフェクト、パレット、フレームサイズ、フレーム数、乱数seed、風などを設定でき、stripまたはgrid配置を選べる。READMEの作者説明では、同じseedと設定で同じ画像になる。

## 目的・背景

- ゲーム向けのピクセルアート煙・炎・爆発素材を、PC上のシミュレーションから生成するツールとして公開されている。READMEは画像生成器を使わず、ローカルで処理すると説明している。

## 依存関係

- README記載の導入条件はNode.js 18以上とgit。READMEは依存パッケージなしと説明している。MCP対応ツールから使う設定例と、AIツールを介さずCLIで実行する例がある。

## 実行条件

- Claude Codeでは `claude mcp add pixel-smoke -- npx -y github:littledungeons/pixel-smoke-mcp` で追加する。`mcpServers` 設定を持つ他のツール向けの設定例も掲載。CLIでは `npx -y github:littledungeons/pixel-smoke-mcp make --effect explosion --palette toxic --seed 7 --gif --output_dir sprites` の形式で実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18以上とgitを用意し、READMEのMCP設定例を利用ツールに追加する。例として「Make a green poison explosion, 64 pixels, 16 frames, and save it in assets/fx」と依頼できる。生成されたシートは等分割し、約12 fpsで再生、テクスチャフィルタリングをオフにする手順もREADMEに記載。

## 変更履歴

- 2026-12-24: 初回登録

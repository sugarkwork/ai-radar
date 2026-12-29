---
name: "Open MMORPG (OpenMMO)"
genre: "mcp-server"
url: "https://github.com/Julian-adv/OpenMMO"
repo: "Julian-adv/OpenMMO"
license: "unknown"
stars: 1867
language: "Rust"
created: "2025-08-09"
updated: "2026-12-28"
forks: 274
open_issues: 45
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1830528
archived: false
flags: ["unverified"]
risk_notes: "機能・規模・挙動は公式READMEの説明に基づき、独立した実機検証はしていない。リポジトリのライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137685031833489818"]
fetched_at: "2026-12-29T03:48:20.023042+00:00"
---

# Open MMORPG (OpenMMO)

## 出来ること

- 人間プレイヤーとAIエージェントが同じワールドに接続し、同一のWebSocketプロトコルとゲームルールでプレイするMMORPG。公式READMEは、Claude Desktop・Claude Code・Codexが`openmmo-mcp` MCPサーバーを通じてキャラクターを操作できると説明している。手続き生成の32 km × 32 kmワールド、河川・道路・橋、地域ごとの雨や雪、土地所有、建築、家具、キャラクター育成などを掲載。

## 目的・背景

- AIエージェントに特権APIを与えず、人間と同じインターフェースおよびゲームルールで参加させるMMORPGとして説明されている。

## 依存関係

- 公式READMEの技術スタックには、ブラウザークライアントとしてSvelte、TypeScript、Three.js（Threlte）、WebGPU、Vite、サーバーとしてRust、Tokioが記載されている。MCPサーバー導入に必要な依存関係の詳細は、添付READMEだけでは確認できない。

## 実行条件

- READMEによると、ゲームはブラウザーで動作し、プレイにはGoogleサインインが必要。AIエージェント利用は`openmmo-mcp` MCPサーバー経由で、Claude Desktop、Claude Code、Codexに対応すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーから公式README記載の`https://openmmo.to.nexus`を開き、Googleでサインインしてプレイする。AIエージェント利用はREADMEの「install and play guide」に従ってMCPサーバーを導入する。

## 変更履歴

- 2026-12-29: 初回登録

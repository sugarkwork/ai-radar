---
name: "OpenGame Game Character Database"
genre: "3d-motion"
url: "https://github.com/opengamehq/game-character-database"
repo: "opengamehq/game-character-database"
license: "unknown"
language: "unknown"
created: "2026-12-22"
updated: "2026-12-30"
forks: 27
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 512
archived: false
flags: ["unverified"]
risk_notes: "モデル本体はGitHubリポジトリ内ではなくOpenGame上で配布される。README記載のモデル数・機能・利用条件は独立検証していない。素材の再配布は禁止とREADMEに記載。 GitHub APIでライセンスを確認できていません。"
stars: 216
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2137851139961851978"]
fetched_at: "2026-12-31T21:32:31.410536+00:00"
---

# OpenGame Game Character Database

## 出来ること

- READMEによると、スタイル・ジャンル・役割・体型でキャラクターを検索できる。各キャラクターはGLBとFBXのモデル、4方向の画像、動作ループを含むと説明されている。Blenderでは、全アニメーションを含むglTF 2.0 GLB（`model_with_animations`）またはキャラクター単体の`model`を利用する案内。リポジトリはカタログとデータを提供し、モデル本体はOpenGame上にある。

## 目的・背景

- ゲーム制作で使うリグ付きキャラクターを検索し、コーディングエージェントやCLI、APIから見つけて取得するためのカタログ。

## 依存関係

- MCP利用時は `https://characters.opengame.io/mcp` をリモートHTTPサーバーとしてMCP対応エージェントに設定する。READMEはAPIキー不要と記載。CLI例は `npx @opengamehq/cli` を使用。

## 実行条件

- README記載のMCP利用はAPIキー不要。Blender等ではglTF 2.0 GLB形式を選ぶ案内がある。モデルの取得・利用に必要なアカウント条件や各種環境要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMCP設定例で、利用中のエージェントに `https://characters.opengame.io/mcp` を登録する。`search_characters`で条件検索し、`get_character`でモデルを取得する。Blender向けにはアニメーション込みのGLBまたは単体モデルを選ぶ。CLIでは `npx @opengamehq/cli characters search knight --style anime` の例がある。README記載の利用条件では、自作ゲームでの利用・改変・販売は無料でクレジット不要だが、モデル素材自体の再配布やアセットパック等への同梱は禁止。

## 変更履歴

- 2026-12-31: 初回登録

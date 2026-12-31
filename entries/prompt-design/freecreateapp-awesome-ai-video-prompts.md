---
name: "Awesome AI Video Prompts"
genre: "prompt-design"
url: "https://github.com/FreeCreateApp/awesome-ai-video-prompts"
repo: "FreeCreateApp/awesome-ai-video-prompts"
license: "MIT"
stars: 23
language: "JavaScript"
created: "2026-10-19"
updated: "2026-12-30"
forks: 3
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 10
size_kb: 5844
archived: false
flags: ["unverified"]
risk_notes: "投稿文はMotionPromptに22,816件の動画例があると述べていますが、このリポジトリのREADMEが記載するのは手書き108件と取り込み2,509件です。両者が同じサービスまたはコレクションを指すかは確認できません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Yarad_ai/status/2138040267081228324"]
fetched_at: "2026-12-31T13:02:53.115432+00:00"
---

# Awesome AI Video Prompts

## 出来ること

- READMEによると、動画生成モデル9種向けの手書きプロンプト108件をモデル別に比較でき、10のオープンソースコレクションから取り込んだ2,509件を検索できます。ローカルCLI、構造変換、プロンプト検証、FreeCreate Studioへのディープリンク生成、読み取り専用MCPサーバーも案内されています。

## 目的・背景

- READMEは、動画生成モデルごとに構造・音声・長さの扱いが異なり、単一形式のプロンプトをそのまま流用すると意図が伝わりにくいという問題を挙げています。同一シーンを複数モデル用に並べ、モデルごとの記述差を見られる構成を説明しています。これはREADMEに記された作者側の説明です。

## 依存関係

- READMEにはランタイム依存関係なしと記載されています。MCPサーバー設定例ではnpx経由でGitHubリポジトリを指定しています。

## 実行条件

- READMEのバッジにはNode.js 18以上とあります。Claude Desktop、Cursor、VS Code向けのMCP設定例も掲載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、リポジトリを取得して `node bin/cli.mjs list --models` でモデル一覧を表示し、`node bin/cli.mjs search "architectural dusk"` で検索します。取り込みライブラリは `node bin/cli.mjs find "rain neon" --limit 5`、MCPサーバーは `node bin/cli.mjs mcp` で起動する手順です。

## 変更履歴

- 2026-12-31: 初回登録

---
name: "clawvisual AI"
genre: "agent-framework"
url: "https://github.com/clawvisual/clawvisual"
repo: "clawvisual/clawvisual"
license: "MIT"
stars: 20
language: "TypeScript"
created: "2026-03-05"
updated: "2026-03-13"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19093
archived: false
flags: ["unverified"]
risk_notes: "READMEのローカル実行例ではLLM_API_KEYが必要。実画像生成にはGEMINI_API_KEYとNANO_BANANA_MODELの設定が案内され、設定がない場合はフォールバックや品質低下があり得ると記載されている。独立した実用性・再現性の確認はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124054205619147225"]
fetched_at: "2026-12-26T11:07:54.875714+00:00"
---

# clawvisual AI

## 出来ること

- 長文またはURLを入力し、SNS投稿向けのカルーセル構成、タイトル、本文、ハッシュタグ、スライド文案と生成画像を出力する。READMEではX、Instagram、Xiaohongshuなどを用途例として挙げ、縦長・正方形・ストーリー・横長の比率に対応すると説明している。MCP互換サービスとして他のエージェントから呼び出す構成も案内されている。

## 目的・背景

- READMEは、クリエイターや成長支援チーム、エージェントワークフローの構築者向けのURLからSNSカルーセルを作るツールと説明している。現在の本番向け重点はlongform_digestモードと記載されている。

## 依存関係

- Webのクイックスタートではnpm installを実行し、LLM_API_KEYを設定する。実画像生成にはGEMINI_API_KEYとNANO_BANANA_MODELも設定するよう案内されている。LLM_API_URLとLLM_MODELにはOpenRouterとGemini Flashの既定値が示されている。

## 実行条件

- READMEにはWeb開発サーバー、npmグローバルCLI、Dockerでの起動方法が記載されている。Webではnpm run devで起動する。LLM_API_KEYが必要で、実画像生成の設定がない場合はフォールバック画像などに切り替わる可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してnpm installを実行し、.env.local.templateを.env.localへコピーする。LLM_API_KEYを設定してnpm run devを起動し、ブラウザーで表示されたローカルURLを開く。入力欄に長文またはURLを渡し、生成されたカルーセルを確認する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "PixVerse API CLI / MCP"
genre: "video-gen"
url: "https://github.com/PixVerseAI/enterprise"
flags: ["unverified"]
risk_notes: "生成にはクレジットを消費する場合がある。V7はアカウントのアクセス権が必要。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "PixVerseAI/enterprise"
stars: 31
forks: 4
open_issues: 0
size_kb: 1184
language: "JavaScript"
created: "2026-11-15"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 7
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2133939774536970520"]
fetched_at: "2026-12-23T11:07:41.633982+00:00"
---

# PixVerse API CLI / MCP

## 出来ること

- テキスト、画像、複数の参照素材から動画を生成できる。READMEでは首尾フレーム指定と動画延長の既定モデルはV6。DSH、CLI、MCPから利用する手順がある。

## 目的・背景

- PixVerse V7などの動画生成機能をターミナルやAIアシスタントから操作するための公式リポジトリ。生成後はタスクIDで完了を確認する。

## 依存関係

- DSH方式はGitと指定版のDSH Desktopが必要。CLIはPython 3.10以上とuvが必要。MCPはStreamable HTTPとカスタムヘッダー対応クライアントが必要。

## 実行条件

- DSHでは本番OpenAPIキーを設定し、地域と残高を確認する。CLIとMCPではPIXVERSE_OPENAPI_KEYをローカル環境に設定する。キーをチャットやソース管理に含めない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. DSH Desktopの0.2.1-rc.4、0.3.0-rc.3または0.3.0-rc.4を使用する。
2. Plugins → Installed → Experimental pluginsでCustom plugin indexesを有効にする。
3. Discover → Add index sourceに https://raw.githubusercontent.com/PixVerseAI/enterprise/dsh-index/index.json を指定する。
4. PixVerse EnterpriseからPixVerseを選び、リポジトリとplugin/dshを確認してインストール、有効化する。
5. PixVerse → Home → Set upに本番キーを保存し、地域と残高を確認する。生成時は費用を確認し、返されたIDで完了を確認する。

## 変更履歴

- 2026-12-23: 初回登録

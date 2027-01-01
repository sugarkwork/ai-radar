---
name: "Muse Bridge"
genre: "mcp-server"
url: "https://github.com/filmpain/Meta-Muse-MCP-Bridge"
repo: "filmpain/Meta-Muse-MCP-Bridge"
license: "MIT"
stars: 8
language: "Shell"
created: "2026-12-04"
updated: "2026-12-15"
forks: 3
open_issues: 0
commits_30d: 28
commit_cadence: "daily"
commits_90d: 28
size_kb: 1117
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindows対応は未テストとされている。新規マシンへの一連の導入と、新規Tailscaleアカウントでの初回承認も未確認。DaVinci ResolveはStudio版のみMCP対応と記載されている。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138305361358606712"]
fetched_at: "2027-01-01T00:17:04.914680+00:00"
---

# Muse Bridge

## 出来ること

- Muse Bridgeは、MuseからPC上のアプリを操作するためのブリッジ。READMEはBlenderをコミュニティ製mcp-for-blenderサーバー経由で接続できると説明している。ArtCraft各アプリ、任意のstdio MCPサーバー、After Effects、DaVinci Resolve Studioにも言及がある。

## 目的・背景

- Museはクラウド上で動作するため、READMEではMuseからローカルの127.0.0.1へ直接接続できない点を説明している。Muse向けにはTailscaleでプライベートネットワークを作り、HTTPS経由でブリッジに接続する。プロジェクトはMuse、Blackmagic Design、Tailscaleとは無関係の独立した非公式プロジェクトと明記されている。

## 依存関係

- READMEによると、Muse向け接続にはTailscale、Museアカウント、ブリッジを動かすPC、操作対象アプリ、インターネット接続が必要。Pythonは事前インストール不要で、適切なものがなければ初回起動時に取得すると記載されている。

## 実行条件

- README記載の実証状況は2026年12月時点のApple silicon搭載Mac 1台。Windows対応は記述されているが未テスト。DaVinci ResolveはStudio版のみMCPアクセス可能とされ、無料版には接続経路がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、GitHubからZIPを取得して展開し、MacではMuse Bridge.command、WindowsではMuse Bridge.batを起動、パネルのチェックリストに沿ってTailscaleと接続アプリを設定し、ブリッジを開始する流れ。Museにはブリッジのアドレスとトークンを設定する。READMEはトークンをパスワードとして扱い、テスト用プロジェクトとバックアップを使うよう案内している。

## 変更履歴

- 2027-01-01: 初回登録

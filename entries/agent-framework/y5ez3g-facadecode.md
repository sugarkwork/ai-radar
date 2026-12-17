---
name: "Facade Code"
genre: "agent-framework"
url: "https://github.com/y5ez3g/facadecode"
repo: "y5ez3g/facadecode"
license: "MIT"
stars: 785
language: "Rust"
created: "2026-10-11"
updated: "2026-12-14"
forks: 58
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 108447
archived: false
flags: ["unverified"]
risk_notes: "メモリ使用量、100台以上での動作安定性、ダウンロード容量などの性能値はREADMEに記載された作者側の主張で、独立した測定結果ではありません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/RealMarvelX/status/2121843372973281379"]
fetched_at: "2026-12-17T19:08:29.096317+00:00"
---

# Facade Code

## 出来ること

- Rust製のエージェント協調フレームワークとIDE用エージェントパネル。Claude CodeやCodexなどのCLIを個別のPTYで実行し、エージェントやターミナルの操作機能をMCP経由で提供する。複数マシンをSSHのマルチホップ経路で接続する分散エージェントクラスター機能もREADMEで説明されている。対応CLIとしてClaude Code、Codex、Antigravity CLI、Muse Code、OpenCode、Pi、Oh My Pi、Grok Build、Devin CLI、Kiro CLI、Qoder CLI、GitHub Copilot CLIを列挙。

## 目的・背景

- 多くのエージェントを動かし、エージェント間のメッセージを維持する協調環境を提供する。IDE拡張はエージェントの起動とターミナル表示を行うパネルを追加し、Facade Frameworkを自動インストールするとREADMEに記載。

## 依存関係

- エージェントCLIを利用する構成では各CLIが必要。MCP対応アプリとの統合が可能とREADMEに記載されている。具体的な依存バージョンはREADMEから確認できない。

## 実行条件

- IDE拡張はVS Code MarketplaceまたはOpen VSXから入手可能。FrameworkはMCP対応アプリへの統合を想定し、複数マシンの接続にはSSHを使用する。対応OSや必要なバージョンなどの詳細条件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall & Quickstartを参照。IDEパネルを使う場合はVS Code MarketplaceまたはOpen VSXからFacade Extensionをインストールする。

## 変更履歴

- 2026-12-17: 初回登録

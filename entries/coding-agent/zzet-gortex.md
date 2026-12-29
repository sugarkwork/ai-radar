---
name: "Gortex"
genre: "coding-agent"
url: "https://github.com/zzet/gortex"
repo: "zzet/gortex"
stars: 3093
forks: 444
open_issues: 437
size_kb: 102152
language: "Go"
created: "2026-04-06"
updated: "2026-12-29"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/0xGky/status/2137844825668096189"]
fetched_at: "2026-12-29T17:14:07.428517+00:00"
---

# Gortex

## 出来ること

- 作者によると、リポジトリのシンボル、呼び出し、型、ルートなどをグラフ化し、MCPまたはCLI経由でコーディングエージェントに提供する。複数リポジトリ間のAPI契約の照合、変更の影響確認、シンボル単位の編集、書き込み前のプレビューに対応する。解析結果の正確性や実用性は未検証。

## 目的・背景

- 検索とファイル読み取りを繰り返すコード調査を支援するため、ファイルの変更に応じて更新されるコードグラフを共有する。READMEは、1つのローカルデーモンを複数のエージェントやGit worktreeから利用できると説明している。

## 依存関係

- READMEは、配布バイナリのインストール時・起動時にnpmやpipなどのパッケージレジストリから依存関係を解決する必要はないと説明している。

## 実行条件

- READMEにはmacOS、Linux、Windowsの対応が示されている。Claude Code、Codex CLI、Cursorなどのコーディングエージェントに対応すると記載されている。実機での動作と手順の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたmacOS / Linux向け手順は、`curl -fsSL https://get.gortex.dev | sh` でインストールし、`gortex install --start --track` でエージェントの設定とデーモンの起動を行い、対象リポジトリで `gortex init` を実行するというもの。Windows向けのPowerShellコマンドもREADMEに記載されている。コマンドは実行していない。

## 変更履歴

- 2026-12-29: 初回登録

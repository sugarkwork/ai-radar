---
name: "Scrawl"
genre: "coding-agent"
url: "https://github.com/kitlangton/scrawl"
repo: "kitlangton/scrawl"
license: "MIT"
stars: 1083
language: "Rust"
created: "2026-10-14"
updated: "2026-12-12"
forks: 112
open_issues: 58
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 15466
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2125482617529327793"]
fetched_at: "2026-12-28T13:48:01.205286+00:00"
---

# Scrawl

## 出来ること

- 画面、音声、画面上の書き込みを記録し、注釈付きキーフレームの一覧画像、各キーフレームの高解像度画像、時刻に対応した文字起こしと操作履歴、JSONマニフェストを含む素材一式にまとめる。Claude Code、OpenCode、Codexなど向けのAgent Skillがあり、録画素材の確認や特定時刻・発言周辺のフレーム抽出、OpenCodeへの送信、MP4書き出しなどを行える。

## 目的・背景

- 画面の不具合を文章だけで説明する代わりに、録画、音声説明、クリック、画面上の注釈をまとめてAgentに見せる用途。READMEでは、Skillを使うAgentが一覧画像と文字起こしを確認し、説明中の該当箇所のフレームを開く手順を案内している。

## 依存関係

- Agent Skillの導入例は `bunx skills add kitlangton/scrawl`。macOSでのビルド・実行例にはCargoコマンドが掲載されている。通常のアプリ利用に必要な追加依存関係はREADMEに明記なし。

## 実行条件

- macOS版はApple silicon搭載MacとmacOS 15以降が必要。ライブ文字起こしとLiquid GlassにはmacOS 26が必要とREADMEに記載。Windows版はWindows 10 (2004)以降、x64向けのプレビューで、未署名のためWindowsの保護警告が表示される場合がある。画面・システム音声録音、マイク、アクセシビリティの許可が必要。接続ケーブル経由のiPhone録画ではカメラ許可を求める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. macOSでは公式サイトからDMGを入手するか、`brew install --cask kitlangton/tap/scrawl` を実行する。Windowsでは公式サイトまたはGitHub ReleasesのZIPを展開して `scrawl.exe` を起動する。
2. Agent Skillを `bunx skills add kitlangton/scrawl` で導入する。
3. 画面録画のショートカット `⌥⇧S` を押し、説明しながら操作・注釈を加える。もう一度押して終了する。
4. 生成された素材をAgentに渡す。必要に応じて `scrawl zoom <bundle> --at 0:12` などで該当時刻のフレームを詳しく確認する。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "agent-sim"
genre: "coding-agent"
url: "https://github.com/Developing-Gamer/agent-sim"
repo: "Developing-Gamer/agent-sim"
flags: ["unverified"]
risk_notes: "READMEは「Status: early」とし、粗い部分があると説明している。紹介されている機能や性能の独立した動作確認は未実施。"
stars: 740
forks: 68
open_issues: 0
size_kb: 6024
language: "Rust"
created: "2026-11-21"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135689109255696804"]
fetched_at: "2026-12-23T17:42:01.234985+00:00"
---

# agent-sim

## 出来ること

- READMEによると、x86Simが動かすLinux上のiOSシミュレーターを、CLIまたはMCPサーバー経由で操作できる。画面をテキストとして読み取り、タップ、入力、スクロール、アプリ起動、.ipaのインストールなどを行う手順が掲載されている。ブラウザーで画面を表示する機能や、複数操作をまとめるbatchも説明されている。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、x86-64 Linux VM上でx86Simが実行するiOSシミュレーターに、エージェントがiOSアプリをテストするための操作層を加えるプロジェクトと説明している。

## 依存関係

- READMEのクイックスタートはUbuntu 24.04のx86-64 Linuxを前提とし、x86SimとAppleのiOS runtimeをセットアップする。ソースからビルドする場合はcargo build --releaseを使い、ブラウザーストリーム用エンコーダーのアセンブリーを有効にするにはnasmを先にインストールするよう記載されている。

## 実行条件

- README記載のクイックスタート条件は、x86-64 Linux、Ubuntu 24.04、CPU 8コア以上、メモリー16 GB、空きディスク40 GB。セットアップには6〜10分、初回起動にはCPUに応じて12〜30秒かかるとの記載がある。所要時間はREADMEの説明であり、独立計測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順:
```sh
curl -fsSL https://raw.githubusercontent.com/Developing-Gamer/agent-sim/main/install.sh | bash
agent-sim setup
agent-sim up
agent-sim snapshot
```
MCP利用例は `claude mcp add agent-sim -- agent-sim mcp`。

## 変更履歴

- 2026-12-23: 初回登録

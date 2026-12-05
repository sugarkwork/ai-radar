---
name: "It"
genre: "coding-agent"
url: "https://github.com/Aaryan-Kapoor/it"
repo: "Aaryan-Kapoor/it"
license: "unknown"
stars: 37
language: "TypeScript"
created: "2026-10-05"
updated: "2026-11-18"
forks: 4
open_issues: 107
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 255146
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinuxで日常利用している一方、macOSとWindowsはテスト機でのみ実行したと記載。ライセンスはsource-availableとされるが、ライセンス名は提示資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119717356284866780"]
fetched_at: "2026-11-24T01:34:14.599820+00:00"
---

# It

> 出典の確認日時: 2026-11-24 01:33 UTC ～ 2026-11-24 01:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- エージェントがホワイトボード、間取り図、レビュー画面などタスクに応じたページを作成し、Itが同じPC上で表示する。ページ上の操作はエージェントに返され、ページから同じエージェントを再開する仕組みも説明されている。Claude Code、Codex、T3 Code、Pi、OpenCode、Hermes Agentに対応するとREADMEに記載。画面はPC、スマートフォン、TV、ペアリングしたブラウザーで利用できる。

## 目的・背景

- チャット画面だけでなく、作業内容に合ったページをエージェントとの対話に使い、所有する複数の画面に表示できるようにする。

## 依存関係

- READMEでは、Itをエージェントと同じ自分のコンピューター上で動作させる構成を説明。画面との接続はホームネットワーク、またはTailscale経由。追加の必須依存関係は提示されたREADMEから確認できない。

## 実行条件

- macOS、Linux、Windows向けのインストール手順がREADMEにある。READMEによればLinuxでは日常利用されており、macOSとWindowsではテスト機でのみ実行されている。画面接続にはコンピューターの電源が入っている必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/Linuxでは `curl -fsSL https://github.com/Aaryan-Kapoor/it/releases/latest/download/install.sh | sh`、Windows PowerShellでは `irm https://github.com/Aaryan-Kapoor/it/releases/latest/download/install.ps1 | iex` を実行する手順がREADMEに掲載されている。READMEはエージェントに「Install It from https://itcan.do and set it up on this computer.」と依頼する方法も案内している。

## 変更履歴

- 2026-12-05: 初回登録

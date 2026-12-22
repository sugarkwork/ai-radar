---
name: "Seep Reverse Lab"
genre: "coding-agent"
url: "https://github.com/angusdevgo/Seep-Reverse-Lab"
flags: ["prompt-injection", "unverified"]
risk_notes: "READMEはモデルの拒否を回避するための BLOCK_NONE injection と cognitive redirection を明記している。エージェントの安全制御に影響する可能性がある。 unverified。実用性・再現性は未確認。READMEの自動修復、監査精度、所要時間は作者の説明であり独立検証していない。添付READMEは末尾が途切れており、完全な導入要件は確認できない。"
repo: "angusdevgo/Seep-Reverse-Lab"
stars: 2898
forks: 1028
open_issues: 5
size_kb: 229449
language: "Lua"
created: "2026-09-23"
updated: "2026-12-21"
archived: false
license: "GPL-3.0"
commits_30d: 2
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134988252985639233"]
fetched_at: "2026-12-21T13:41:39.922519+00:00"
---

# Seep Reverse Lab

## 出来ること

- 作者によると、APK・Windows PE・Linux ELFの解析をMCP経由で統合し、静的解析、知識ベース検索、認可設計の監査レポート作成を支援する。

## 目的・背景

- 分散した逆解析ツールと技術資料をエージェントから扱うためのワークベンチ。

## 依存関係

- READMEはRadare2、JADX、Apktool、Fridaを統合対象として挙げる。IDA Pro MCPは任意。Pi AgentとDeepSeek Harnessでは導入経路が異なる。

## 実行条件

- READMEの対象環境はWindows、Android、Linux。アーキテクチャとしてx86、x64、ARM64を掲示。詳細な前提条件はINSTALL.mdを参照。ライセンス表記はGPL-3.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEからINSTALL.mdを開き、利用するエージェントに対応した導入手順を確認する。DeepSeek Harness向けには setup/dsh-plugin-setup.py が記載されている。許可された検体と隔離環境で利用する。

## 変更履歴

- 2026-12-22: 初回登録

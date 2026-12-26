---
name: "HomeLab OS"
genre: "other"
url: "https://github.com/imetn/homelab-os"
repo: "imetn/homelab-os"
license: "unknown"
stars: 693
language: "Go"
created: "2026-12-23"
updated: "2026-12-24"
forks: 71
open_issues: 8
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2758
archived: false
flags: ["unverified"]
risk_notes: "作者は自身の機器構成でのみ完全に検証したと記載しており、他のハードウェアやネットワークでの適合性は未確認。MITNC-1.0はREADME記載の独自条件付きライセンスで、Anthropicおよび関連会社への許諾を除外すると説明されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2136442755777786027"]
fetched_at: "2026-12-26T02:51:45.572491+00:00"
---

# HomeLab OS

## 出来ること

- 各ネットワークポートや端末のリアルタイム通信速度・遅延、Wi-Fi情報、ネットワークトポロジー、端末の通信停止・速度制限・スケジュール・日次上限、Mihomoのポリシーグループとノード計測、端末・国別プロキシ通信量、回線・LAN・プロキシの速度測定、ストレージ・Samba・Docker管理を提供するとREADMEに記載。宿主機サービス登録、スコープ制限付きトークン、既定で無効のMCPインターフェース、Agent Skillsにも対応すると説明されている。

## 目的・背景

- OpenWrt家庭用ゲートウェイ上で端末の状態を確認・管理するコンソールとして説明されている。READMEでは、ネットワーク変更前のバックアップ、未確認時に独立したデーモンが行うロールバック、救援ページも挙げている。作者は特定の自宅機器構成向けに作成し、その構成でのみ完全に検証したと述べている。

## 依存関係

- README記載の必須環境はOpenWrt、fw4（nftables）、cgroup v2、curl。Wi-Fi情報取得にはゲートウェイ側のopenssh-clientと、SSHを有効化した小米APが必要。Docker、Mihomo（Nikki）、Home Assistant、小米APは任意コンポーネントとして記載されている。

## 実行条件

- x86-64のみ対応。READMEの想定ネットワークはWANがeth0上のPPPoE（pppoe-wan）、LANがbr-lan、時刻設定が北京時間。付属Caddy設定でHTTPSを使うにはCloudflareで管理するドメインが必要と記載。作者の検証環境は特定のx86-64 OpenWrtゲートウェイと小米AP。

対応言語: READMEが示すUI言語は中国語と英語。（出典: https://github.com/imetn/homelab-os）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはClaude CodeまたはCodexなどのAIコーディング支援ツールに、リポジトリのREADME.md、docs/INSTALL.md、SECURITY.md、agent/SITE_CONFIG.mdを読むよう指示し、SSHで機器情報を読み取り専用で調査、適合性と変更予定を提示して同意を得てからバックアップ・設定・付属スクリプトでのデプロイを行う手順を掲載している。実際の配備や動作は確認していない。

## 変更履歴

- 2026-12-26: 初回登録

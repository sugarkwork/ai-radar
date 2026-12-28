---
name: "Lima"
genre: "other"
url: "https://github.com/lima-vm/lima"
repo: "lima-vm/lima"
license: "Apache-2.0"
stars: 22758
language: "Go"
created: "2021-05-14"
updated: "2026-12-28"
forks: 1065
open_issues: 567
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20895
archived: false
flags: ["unverified"]
risk_notes: "投稿者の環境で不適合だった理由や、個別環境での動作は確認できていない。READMEはWindowsからのインストール手順とLinux・NetBSD等の非macOSホスト対応に触れるが、投稿者の構成との適合性までは示していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/kanta13jp1/status/2137423317766168825"]
fetched_at: "2026-12-28T18:13:57.772126+00:00"
---

# Lima

## 出来ること

- 公式READMEによると、Limaはファイル共有とポート転送を自動化してLinux仮想マシンを起動する。Linuxコマンドの実行に加え、containerd、Docker、Kubernetesなどのコンテナ環境にも利用できる。

## 目的・背景

- READMEでは、当初の目的をmacOS利用者へのcontainerdおよびnerdctlの普及として説明し、コンテナ以外の用途にも使えるとしている。

## 依存関係

- READMEに依存関係の具体的な一覧はない。

## 実行条件

- READMEはmacOS以外のホストとしてLinuxやNetBSDなどにも対応すると記載し、Windows向けのPowerShellインストール例も掲載している。投稿者はLinux VMとWindows PCの自身の環境では不適合として除外したと報告しているが、理由や構成の詳細は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のHomebrew手順は `brew install lima` の後に `limactl start`。Windows向けにはPowerShellで `winget install Lima.Lima` と記載されている。Linuxコマンドの実行例は `lima uname -a`。

## 変更履歴

- 2026-12-28: 初回登録

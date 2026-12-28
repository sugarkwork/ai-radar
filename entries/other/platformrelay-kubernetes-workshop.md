---
name: "Kubernetes Practitioner Workshop"
genre: "other"
url: "https://github.com/PlatformRelay/Kubernetes-Workshop"
repo: "PlatformRelay/Kubernetes-Workshop"
license: "0BSD"
stars: 244
language: "JavaScript"
created: "2026-07-03"
updated: "2026-11-16"
forks: 45
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 116711
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2125562402498355404"]
fetched_at: "2026-12-28T20:44:52.591012+00:00"
---

# Kubernetes Practitioner Workshop

## 出来ること

- Kubernetesの基礎からワークロード運用、設定・ストレージ、セキュリティ、Helm、GitOps、Operatorまでを扱うワークショップ教材。READMEによると、SlidevスライドとMarkdownラボ、ブラウザー上のセルフチェッククイズ、PDF資料がある。

## 目的・背景

- 個人学習、チームへの説明、複数日にわたる講習の実施を想定した教材。READMEでは、PodからDeployment、Service、Ingress、Gateway APIへ進む一貫した題材と、共有クラスタまたはkindを使うラボ環境を案内している。

## 依存関係

- スライドをローカルで動かす手順ではNode.js 22とpnpmを指定。READMEはpnpm 11.9.0を有効化してから、`pnpm install --frozen-lockfile`を実行する手順を示している。

## 実行条件

- README記載のローカル実行手順は、リポジトリをcloneし、Node.js 22とpnpmを用意して依存関係をインストールした後、`pnpm dev:day1`を実行する。kindを使うラボ環境の案内もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Try it in sixty seconds」からドキュメントサイトまたはライブデッキを開く。ローカル実行の場合は、リポジトリをcloneしてNode.js 22とpnpmを準備し、`pnpm install --frozen-lockfile`の後に`pnpm dev:day1`を実行する。

## 変更履歴

- 2026-12-28: 初回登録

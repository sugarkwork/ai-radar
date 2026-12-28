---
name: "shirudo"
genre: "other"
url: "https://github.com/shirudo-dev/shirudo"
repo: "shirudo-dev/shirudo"
license: "BSD-2-Clause"
stars: 2971
language: "C"
created: "2026-10-13"
updated: "2026-12-26"
forks: 340
open_issues: 210
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29819
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるJava4Shell攻撃をElasticsearch上で阻止したという実証、およびCodexがシールドを作成・テストする手順は、添付READMEでは確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2125148667116220763"]
fetched_at: "2026-12-28T00:25:21.612196+00:00"
---

# shirudo

## 出来ること

- Linux上で署名済みのmicropatch（upatch）を配布・適用し、適用状態をTPM署名付き証拠で検証するセキュリティ基盤です。upatchにはBPFプログラム、kernel Livepatch、ユーザー空間のランタイムパッチなどを含められます。READMEは脆弱な経路の遮断・置換、ポリシー適用、サンドボックス構築、カーネル強化、プロセスやネットワーク活動の観測などを用途として挙げています。

## 目的・背景

- 更新に時間がかかる組み込み・エッジ機器への緩和策提供などを用途に含むとREADMEに記載されています。投稿が述べる特定攻撃の阻止結果はREADMEで裏付けられていません。

## 依存関係

- 対象ノードはOCIレジストリからupatchを取得します。READMEはupatchのビルド・署名・配布に触れていますが、必要な依存パッケージの一覧は添付資料にありません。

## 実行条件

- Linux向けで、対応アーキテクチャはx86-64、arm64、riscv64です。operatorとtargetで異なるアーキテクチャも利用可能とREADMEにあります。起動時初期化後にノードを保護し、targetは署名鍵を保持しません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはローカルVMのquickstartまたはブラウザー上のgetting-started labを案内しています。具体的な操作手順は添付READMEには記載されていません。

## 変更履歴

- 2026-12-28: 初回登録

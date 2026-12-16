---
name: "InvokeAI"
genre: "image-gen"
url: "https://github.com/invoke-ai/InvokeAI"
repo: "invoke-ai/InvokeAI"
license: "Apache-2.0"
stars: 29363
language: "TypeScript"
created: "2022-08-17"
updated: "2026-12-15"
forks: 3167
open_issues: 346
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 496524
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:02:18.683698+00:00"
---

# InvokeAI

## 出来ること

- 公式READMEによると、Invokeはローカルハードウェアで画像・動画を生成し、レイヤーキャンバス上で編集し、ノードワークフローを作成・実行するためのクリエイティブツールです。キャンバスではマスク範囲のインペインティング、アウトペインティング、領域プロンプト、コントロールレイヤーを利用できると説明されています。

## 目的・背景

- 公式READMEは、画像生成、キャンバス編集、ワークフロー構築を一つのワークベンチにまとめ、オープンモデルを利用する用途を掲げています。

## 依存関係

- 公式READMEは、利用できるモデルファミリーごとにハードウェア要件が異なると案内しています。モデル一覧では例として、FLUX.2は最小VRAM 8 GB、FLUX.1は10 GB、SDXLは8 GBとされています。

## 実行条件

- 公式READMEの記載では、Windows・macOS・Linuxに対応し、NVIDIA・AMD・Intel Arc・Apple Siliconを対象としています。macOS向けLauncherはApple SiliconおよびmacOS 14以降と記載されています。個々のモデルの要件はモデルガイドで確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、まずシステム要件を確認し、Invoke Launcherを使って利用環境向けのインストーラーを入手します。LauncherはInvokeのインストール、更新、起動に使うと説明されています。手動インストールとDockerの案内もあります。

## 変更履歴

- 2026-12-16: 初回登録

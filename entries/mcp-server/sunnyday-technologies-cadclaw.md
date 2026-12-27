---
name: "CADCLAW"
genre: "mcp-server"
url: "https://github.com/sunnyday-technologies/CADCLAW"
repo: "sunnyday-technologies/CADCLAW"
license: "MIT"
stars: 30
language: "Python"
created: "2026-04-18"
updated: "2026-12-26"
forks: 2
open_issues: 5
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 30
size_kb: 94469
archived: false
flags: ["unverified"]
risk_notes: "README抜粋で確認できる範囲では、インストール手順、依存パッケージ、対応OS・実行条件は特定できません。機能や効果は作者の説明であり、独立した実機検証は確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2136962472171176010"]
fetched_at: "2026-12-27T12:39:31.364775+00:00"
---

# CADCLAW

## 出来ること

- 作者のREADMEによると、CADCLAWは利用者が作成したSTEP部品を、コネクタフレームやデータムチェーンに基づくアセンブリ仕様から組み立て、設計インベントリ、BOM、レビュー用画像、組立手順を出力します。STEPアセンブリとBOM JSONに対し、部品インベントリ、干渉、隣接、寸法、向き、浮き部品、色・材質、AP242 PMI、構造、許容差、STEP間比較、BOM照合などの検証ゲートを実行すると説明されています。CADCLAWは形状を生成せず、利用者が作成した部品を配置・検査するツールです。レポートには確認した項目、未確認項目、前提を示すconfidence budgetが含まれるとREADMEに記載されています。

## 目的・背景

- READMEでは、CADアセンブリの部品干渉、BOMと形状の不一致、部品配置の誤りなどを幾何チェックで検出する目的が説明されています。作者は、検査結果が通過しても、工学的判断、構造認証、実物の製作検証を代替しないと明記しています。

## 依存関係

- 確認できたREADME抜粋からは、依存パッケージの一覧やバージョンを特定できません。

## 実行条件

- READMEには、CLI、Pythonライブラリ、ローカルMCPサーバーの利用形態が記載されています。MCPサーバーはローカルで動作し、パスを取るツールが指定ファイルを読み、アセンブリツールが設定済み出力を書き込む場合があります。対応OSやインストール条件は確認できた抜粋に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある例: `cadclaw assemble check-round examples/relative_placement/gantry.yaml`。これはREADME掲載の実行例であり、この環境での実行確認はしていません。

## 変更履歴

- 2026-12-27: 初回登録

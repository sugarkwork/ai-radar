---
name: "ICT — Liquidity Sweep · MSS · FVG"
genre: "finance-quant"
url: "https://github.com/guillemustafa-ux/ict-sweep-mss-fvg"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は10指標、2スクリーナー、1戦略の合集とするが、対象READMEは単一のstrategy()プロトタイプを説明している。 投稿は13本の合集と説明しているが、対象READMEは単一の戦略プロトタイプを説明している。全スクリプトのWebhook対応や収益性は確認できない。"
repo: "guillemustafa-ux/ict-sweep-mss-fvg"
stars: 5
forks: 4
open_issues: 0
size_kb: 63
language: "unknown"
created: "2026-08-20"
updated: "2026-10-26"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/_zheergen/status/2134663818370572501"]
fetched_at: "2026-12-23T22:40:11.542180+00:00"
---

# ICT — Liquidity Sweep · MSS · FVG

## 出来ること

- TradingViewのPine Script v6戦略。流動性スイープ、MSS、FVGを段階的に判定し、指値エントリー、損切り、目標、日次損失ロック、時刻指定の決済をモデル化する。Webhook向けJSONアラートを出力する。注文重複防止やポジション同期は外部サーバー側の役割とされる。

## 目的・背景

- ICTのエントリーモデルをテスト可能な条件に変換する教育用プロトタイプ。作者はLook-ahead A/Bデモでリペイントに関する主張を検証する方法を案内している。収益性を保証するものではない。

## 依存関係

- TradingViewのPine EditorとPine Script v6を使用する。Webhookから実際の注文につなぐ場合、別途ブリッジが必要とREADMEに記載されている。

## 実行条件

- 作者はMNQ、MES、NQ、ESの1～15分足を対象とし、MNQ1!またはMES1!の5分足とkill zones有効を推奨している。スイープ確認、FVG内の指値位置、目標などは入力設定で選択できる。先物には大きな損失リスクがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. TradingViewのPine Editorに `ict-sweep-mss-fvg.pine` の内容を貼り付け、Add to chartを選択する。
2. 対象チャートでkill zonesを有効にし、HUDのSweep → MSS → FVG → Fillを確認する。
3. Look-ahead A/B demoを切り替えて曲線を比較する。詳細な検証手順はREADMEが参照するREPAINTING.mdに記載されている。

## 変更履歴

- 2026-12-23: 初回登録

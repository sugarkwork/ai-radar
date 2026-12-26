---
name: "TradingAgents-CN Community Edition"
genre: "finance-quant"
url: "https://github.com/hsliuping/TradingAgents-CN"
flags: ["unverified"]
risk_notes: "投資助言ではなく学習・研究用とREADMEに明記。分析結果や模擬取引の有効性、実運用での成績は独立確認していない。READMEではコミュニティ版を「コアエンジン Apache-2.0 + アプリケーション層 proprietary」の混合ライセンスとしている。 GitHub APIでライセンスを確認できていません。"
repo: "hsliuping/TradingAgents-CN"
stars: 33456
forks: 6920
open_issues: 139
size_kb: 102327
language: "Python"
created: "2025-06-26"
updated: "2026-12-02"
archived: false
license: "unknown"
commits_30d: 13
commits_90d: 20
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2136708515368759712"]
fetched_at: "2026-12-26T18:36:57.362542+00:00"
---

# TradingAgents-CN Community Edition

## 出来ること

- 公式READMEの説明では、A株の単一銘柄・一般テーマ研究、自然言語による株式スクリーニング、複数の分析役による研究、模擬取引、学習機能を備える。v3.0の主な機能として、自然言語選股、Agentによる分析経路の自動計画、Skillの生成・検証・登録を挙げている。これらはREADMEに記載された機能説明であり、分析精度や投資上の有効性を示す独立実測ではない。

## 目的・背景

- READMEは、本プロジェクトをA株の研究補助・学習用システムと位置づけ、AI生成内容は投資助言ではないと明記している。コミュニティ版はコアエンジンがApache-2.0、アプリケーション層が専有ソース提供の混合ライセンス。Pro版の機能・ライセンスはコミュニティ版と異なると説明されている。

## 依存関係

- 手動導入のREADME記載要件はPython 3.11、Node.js 18以上、MongoDB 7.0以上（8.0推奨）、Redis 6以上（7推奨）。READMEにはLLM APIキーをシステム設定で登録する旨もあるが、利用するモデルや料金・キー要件の詳細はここでは確定できない。

## 実行条件

- README記載の一括導入対象はWindows 10/11、macOS 12以降、Debian系Linux（Ubuntu 20.04以上／Debian 11以上）、RHEL系Linux（記載された8〜9系）。手動導入ではMongoDBとRedisを別途用意し、設定後にバックエンドとフロントエンドを起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの一括導入手順では、WindowsはPowerShellで公式リポジトリのinstall.ps1を取得して実行、Linux/macOSはinstall.shをbashへ渡す。手動導入ではリポジトリをcloneし、Python 3.11の仮想環境を作成、`pip install -e .`、`.env`を設定し、MongoDB・Redisを起動してから`uvicorn app.main:app`とフロントエンドの`npm install`、`npm run dev`を実行する。ここでは手順を実行していない。

## 変更履歴

- 2026-12-26: 初回登録

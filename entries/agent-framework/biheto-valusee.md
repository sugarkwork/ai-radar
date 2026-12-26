---
name: "ValuSee 见值"
genre: "agent-framework"
url: "https://github.com/biheto/ValuSee"
repo: "biheto/ValuSee"
license: "MIT"
stars: 48
language: "Python"
created: "2026-08-08"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 16
size_kb: 92153
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は無料APIと限限ゲームを監視する話をしているが、対象リポジトリのREADMEは買い物比較、商品SKU照合、商品価格監視と購入後管理を説明している。投稿にある用途との一致は確認できない。 投稿は無料API・限限ゲームの監視を述べていますが、READMEが説明するのは商品比較、価格監視、購入後管理です。投稿の対象とこのリポジトリが同一であることや、投稿にある「100情報源」「過去90日価格」の機能は確認できません。README記載の機能・手順は独立検証していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/WuBistro2/status/2133082136739484112"]
fetched_at: "2026-12-26T04:38:56.054141+00:00"
---

# ValuSee 见值

## 出来ること

- READMEによると、商品リンク・スクリーンショット・購入要件を入力し、商品やSKUの照合、実質価格の計算、レビュー根拠とリスクの整理、購入候補の比較を行う。目標価格を設定した価格監視と通知、購入後の保価・返品・保証期限管理も説明されている。投稿にある無料APIや限限ゲームの監視はREADMEに記載されていない。

## 目的・背景

- 表示価格だけでなく、仕様やSKU、割引条件、販売店、售後条件を含めて購入候補を比較し、根拠となる価格・仕様・結論を出典に戻って確認できるようにすることを目的としている、とREADMEは説明している。

## 依存関係

- README記載の主な構成は、Python 3.11以降、FastAPI、LangGraph、LangChain、PostgreSQL、Redis、RabbitMQ、S3互換ストレージ、React 18、TypeScript、Vite 6。ローカル起動手順ではNode.js 20以降とnpmも必要。

## 実行条件

- READMEのローカル手順は、Python 3.11以降、Node.js 20以降、npmを前提とする。バックエンドを仮想環境にインストールし、Webフロントエンドをビルドしてから `python -m uvicorn app.main:app --reload --port 8100` で起動する。智能对比には利用者自身のOpenAI互換テキスト・画像サービスの設定が必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneし、`python -m venv .venv` で仮想環境を作成。OSに応じて有効化し、`pip install -e ".[dev]"` を実行して `.env.example` を `.env` にコピーする。次に `web` で `npm install` と `npm run build` を実行し、ルートに戻って `python -m uvicorn app.main:app --reload --port 8100` を起動する。

## 変更履歴

- 2026-12-26: 初回登録

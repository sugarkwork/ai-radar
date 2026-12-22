---
name: "MiroFish"
genre: "agent-framework"
url: "https://github.com/666ghj/MiroFish"
repo: "666ghj/MiroFish"
license: "AGPL-3.0"
stars: 88635
language: "Python"
created: "2025-11-26"
updated: "2026-10-16"
forks: 13416
open_issues: 279
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 16817
archived: false
flags: ["unverified"]
risk_notes: "予測精度や政策・広報判断への有効性はREADMEで独立検証されていません。LLM APIの利用料金・上限はプロバイダーとモデルに依存し、Zep Cloudの無料枠の条件もREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135390151778140244"]
fetched_at: "2026-12-22T20:11:16.362847+00:00"
---

# MiroFish

## 出来ること

- 公式READMEは、現実のニュース・政策案・金融シグナルなどからシード情報を抽出し、個別の性格・長期記憶・行動ロジックを持つエージェントが相互作用するデジタル環境を構築すると説明しています。利用者は資料をアップロードして自然言語で予測要件を記述し、予測レポートと対話可能な環境を得るとされています。これらはREADMEに記載されたプロジェクト側の機能説明であり、予測精度や実社会での有効性を独立に確認した結果ではありません。

## 目的・背景

- READMEは、政策・広報案のリスクなしの試行や、小説の展開・想像上のシナリオの探索を用途例として掲げています。エンジンはOASIS（CAMEL-AI）のシミュレーション基盤を利用すると記載されています。用途の有効性は独立検証されていません。

## 依存関係

- 公式README記載のソースコード導入では、Node.js 18以上、Python 3.11以上3.12以下、uvが前提です。LLM APIキーとZep Cloud APIキーも必要とされています。LLM APIはOpenAI SDK形式のAPIをサポートするとREADMEにあります。

## 実行条件

- READMEは、LLM_API_KEY、LLM_BASE_URL、LLM_MODEL_NAME、ZEP_API_KEYを.envに設定するよう案内しています。例としてQwen-plusとDashScope互換エンドポイントを示しています。APIの料金・利用上限は選択した提供元とモデルに依存します。

対応言語: READMEから利用者向けの自然言語対応範囲は確認できません。READMEは英語・中国語版を案内していますが、それは機能の対応言語を示す根拠ではありません。（出典: https://github.com/666ghj/MiroFish）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのソースコード導入手順：1) `cp .env.example .env` を実行し、.envに必要なAPIキー等を設定。2) ルートで `npm run setup:all` を実行して全依存関係を導入。個別導入なら `npm run setup` と `npm run setup:backend`。3) `npm run dev` でフロントエンドとバックエンドを起動します。Dockerの場合は.envを用意し `docker compose up -d` を実行します。README記載の手順であり、この環境での実行確認はしていません。

## 変更履歴

- 2026-12-22: 初回登録

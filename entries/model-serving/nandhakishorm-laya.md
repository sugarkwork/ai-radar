---
name: "Laya"
genre: "model-serving"
url: "https://github.com/NandhaKishorM/laya"
flags: ["unverified"]
risk_notes: "投稿の33msという速度は測定環境が提示されたREADMEの該当記述では不明。投稿のRouterによる呼び出し手順は確認できず、READMEのAgent APIを掲載する。"
repo: "NandhaKishorM/laya"
stars: 36495
forks: 3269
open_issues: 116
size_kb: 27435
language: "Python"
created: "2026-09-18"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/HongKongAbcd/status/2135167523528253898"]
fetched_at: "2026-12-23T22:32:25.898527+00:00"
---

# Laya

## 出来ること

- READMEによると、文章などを選択肢に分類し、回答、確率、予測集合、保留フラグ、振り分け先を返す。画像・音声・動画も扱うと説明されている。

## 目的・背景

- 問い合わせの担当部署選択など、自由文の生成を伴わない判断をワークフローに組み込む。READMEは曖昧な入力をレビューへ回すrouteの利用を推奨している。

## 依存関係

- Pythonパッケージlaya。新エンジンを使う場合、READMEではvegamlがlayaとともにインストールされると説明している。HTTPサーバー、MCP、ONNXなどは追加機能として案内されている。

## 実行条件

- Python 3.10以上。READMEではAgent()は0.6.0以降、英語エンコーダーを既定で読み込む。新エンジンを使うにはAgent(vegaml=True)を指定する。

対応言語: READMEは多言語チェックポイントについて100以上の言語と記載。個別言語の一覧は添付範囲では不明。（出典: https://github.com/NandhaKishorM/laya）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install -U laya` を実行し、次の例を使用する。
```python
import laya
agent = laya.Agent(vegaml=True)
out = agent.predict("We were billed twice for March. Refund it today or we cancel.", {"department": {"type": "choice", "instructions": "Which department should handle this?", "criteria": {"billing": "invoices, refunds", "technical": "bugs, outages"}}})
print(out["answers"]["department"]["choice"])
```

## 変更履歴

- 2026-12-23: 初回登録

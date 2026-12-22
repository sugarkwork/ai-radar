---
name: "Sequoia-X"
genre: "finance-quant"
url: "https://github.com/sngyai/Sequoia-X"
repo: "sngyai/Sequoia-X"
license: "unknown"
stars: 9391
language: "Python"
created: "2018-07-20"
updated: "2026-12-21"
forks: 1814
open_issues: 44
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 22366
archived: false
flags: ["unverified"]
risk_notes: "投稿はBaoStockを無料の既定データ源として述べているが、READMEでは既定源はTickFlowで、BaoStockは選択可能な別プロバイダー。投稿の所要時間はREADMEで確認できない。実用性・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134310286395937063"]
fetched_at: "2026-12-21T18:01:35.375963+00:00"
---

# Sequoia-X

## 出来ること

- A株の日足データを使い、海龟突破（TurtleTrade）、均線＋放量突破（MaVolume）、高窄旗形突破（HighTightFlag）、涨停洗盘（LimitUpShakeout）、上昇トレンド中の跌停反包（UptrendLimitDown）、欧奈尔RPS相対強度突破（RpsBreakout）の6種の行情選別戦略を実行し、結果をFeishuグループへ推送する。READMEは定向増発公告の監視戦略も別途記載している。これらはREADMEの機能説明であり、選別成績や投資効果を示す独立検証ではない。

## 目的・背景

- 作者は、A株市場向けに日次で銘柄を選別し、終値後に結果をFeishuへ送るシステムとして説明している。元投稿はBaoStockを無料データ源として紹介しているが、READMEでは既定のデータ源はTickFlowであり、BaoStockは選択可能な別プロバイダー。投稿にある処理時間はREADMEで確認できない。

## 依存関係

- READMEのクイックスタートではPythonパッケージを`uv sync`または`pip install .`で導入する。データ源は既定のTickFlowのほか、BaoStock、AkShare、Tushare Proを選べる。Feishuへの通知にはWebhook URLの設定が必要。

## 実行条件

- README記載の環境要件はPython 3.10以上。Docker Composeはlinux/amd64を使用し、ARM環境ではamd64エミュレーションが必要とされる。Tushare Pro利用には日線、復権因子、日次指標、取引日カレンダーの権限があるトークンを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、依存関係を`uv sync`または`pip install .`で導入し、`.env.example`を`.env`へコピーしてFeishu Webhook URLと必要なデータ源設定を記入する。主データ源の履歴が未作成なら`python main.py --backfill`で初回補完し、その後`python main.py`を実行する。READMEは取引日ごとの終値後に実行するcrontab例も示している。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "chanlun-engine-skill"
genre: "finance-quant"
url: "https://github.com/adsorgcn/chanlun-engine-skill"
repo: "adsorgcn/chanlun-engine-skill"
license: "MIT"
stars: 26
language: "Python"
created: "2026-08-24"
updated: "2026-12-06"
forks: 15
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 163
archived: false
flags: ["unverified"]
risk_notes: "売買判定・スキャン速度・構造一致率などはREADME内のプロジェクト側の主張で、独立検証は確認できていない。日足ベースで分足の次級別確認がなく、最新シグナルは翌日に変わる可能性がある。背馳のMACD判定は近似とREADMEに記載。出力は利益を保証せず、投資助言ではないとREADMEに明記されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2136636173661725023"]
fetched_at: "2026-12-26T02:23:47.143348+00:00"
---

# chanlun-engine-skill

## 出来ること

- READMEによると、包含関係を処理して分型・筆・線段・中枢を計算し、一買・二買・三買などの売買候補と失効価格を提示する。MACDを用いた背馳の近似判定、A株の一括スキャン、日足と週足の分析にも対応すると作者は説明している。これらの機能・性能はREADME上の説明であり、独立検証は確認できていない。

## 目的・背景

- READMEでは、構造計算を決定的なプログラムに任せ、AIは結果を説明する設計としている。作者は、同一データで二つの計算エンジンを比較した際の中枢一致率を0.0〜0.42と報告し、AIに直接構造を推定させると結論が安定しない理由として挙げている。この比較結果は作者の報告で、独立検証は確認できていない。

## 依存関係

- READMEの開発者向け手順は `npx skills add adsorgcn/chanlun-engine-skill`、`python scripts/setup_env.py --recommended`、`python scripts/get_data.py`、`python scripts/chan_engine.py`。READMEは推奨環境設定で無料の行情ソースを導入すると説明し、既定のakshare経由は登録不要としている。

## 実行条件

- README記載の例では、Python環境を設定したうえで日足CSVを取得し、`python scripts/chan_engine.py --symbol 600519.SH --csv k.csv` を実行する。任意の提供元の日足CSVも利用可能で、必要列は `date,open,high,low,close,volume` と記載。AI助手としてWorkBuddy、Claude Code、Codex、OpenClawを挙げている。OS、必要Python版、各ツールの最低バージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発者向け例：
```bash
npx skills add adsorgcn/chanlun-engine-skill
python scripts/setup_env.py --recommended
python scripts/get_data.py --symbol 600519 --out k.csv
python scripts/chan_engine.py --symbol 600519.SH --csv k.csv
```
データ取得には既定でakshareを使うとREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録

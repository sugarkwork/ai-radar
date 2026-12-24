---
name: "Waddah Attar Explosion V2 [SHK] の Python 移植"
genre: "finance-quant"
url: "https://github.com/edyatl/waddah-attar-explosion"
repo: "edyatl/waddah-attar-explosion"
license: "unknown"
stars: 2
language: "Jupyter Notebook"
created: "2023-04-18"
updated: "2023-04-18"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13
archived: false
flags: ["unverified"]
risk_notes: "READMEは30分足向けと述べ、売買条件やパラメータ調整を説明していますが、バックテスト期間・手数料・検証条件・実績は確認できません。売買成績や利益を示す根拠として扱えません。ライセンスは不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/_zheergen/status/2133728414993625426"]
fetched_at: "2026-12-24T22:06:59.063330+00:00"
---

# Waddah Attar Explosion V2 [SHK] の Python 移植

## 出来ること

- Waddah Attar Explosion V2 [SHK] 指標をPythonに移植したリポジトリです。README掲載の指標コードでは、MACDの変化を感度係数で調整した値、ボリンジャーバンド幅、ATR由来のDead Zoneを計算し、上昇・下降側の値と各ラインを出力します。READMEはこれらをトレンド方向や強さの確認に使う構成として説明しています。

## 目的・背景

- READMEによると、移植対象はLazyBearによるTradingView版 Waddah Attar Explosion V2 [SHK] で、暗号資産市場向けの変更はShayanKMによるものです。READMEは30分足向けと述べていますが、その推奨や指標の有効性は独立検証されたものとして確認できません。

## 依存関係

- READMEには、CythonベースのTA-Lib用Pythonラッパーを使うと記載されています。

## 実行条件

- PythonとTA-Lib用Pythonラッパーの使用はREADMEに記載されています。対応するPython・TA-Libのバージョン、導入手順、OS条件は添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEには実行コマンドや具体的な導入手順がありません。掲載された指標コードには、EMA、SMA、標準偏差、RMA、true rangeを使う計算式と、感度・EMA期間・BB期間・標準偏差倍率の初期値が記載されています。READMEは各パラメータを調整可能と説明していますが、実行方法は確認できません。

## 変更履歴

- 2026-12-24: 初回登録

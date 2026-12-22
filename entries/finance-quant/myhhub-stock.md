---
name: "InStock 股票系统"
genre: "finance-quant"
url: "https://github.com/myhhub/stock"
repo: "myhhub/stock"
license: "Apache-2.0"
stars: 15705
language: "Python"
created: "2023-03-21"
updated: "2026-04-02"
forks: 3188
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 27582
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "公式READMEがNavicat用の破解補丁と抽出コードを案内している。対象リポジトリの説明内にある具体的な問題として記録。 READMEのバックテスト、形態認識、計算性能に関する効果は作者の説明で、独立検証されていない。READMEにはNavicatの破解補丁の入手・適用手順も記載されているため、利用には法的・安全上の問題があり得る。データ取得元の利用条件や自動取引の実運用条件は確認できていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122648190889656526"]
fetched_at: "2026-12-22T21:42:14.479756+00:00"
---

# InStock 股票系统

## 出来ること

- 公式READMEによると、日次の株式・ETFデータ取得、テクニカル指標・チップ分布の計算、61種類のK線形態認識、複数条件による選股、選股結果の検証・バックテストに対応する。Web表示はPC、タブレット、スマートフォン向けと説明されている。自動取引機能も記載されているが、READMEでは金銭に関わるリスクを理由に、組み込み例以外の取引戦略を提供していないとしている。これらはREADMEの機能説明であり、投資成果や実運用での有効性を示す独立検証ではない。

## 目的・背景

- READMEでは、データ収集、指標計算、形態認識、選股、バックテストをまとめた株式分析システムとして説明されている。独自のデータ取得や選股戦略を拡張できるよう、取得方法や戦略テンプレートを用意したとしている。

## 依存関係

- READMEの通常インストール手順ではPython 3.11、MySQL、TA-Libの共有ライブラリとヘッダー、requirements.txt記載のPython依存ライブラリを案内している。Navicatは任意のDB管理ツールとして挙げられている。

## 実行条件

- READMEはWindows、Linux、macOSとDockerイメージに対応すると説明している。通常インストールの具体例はWindows向けで、MySQLの接続設定をdatabase.pyで変更する手順がある。データ収集にはサイト側の頻度制限があり得るとして、READMEはCookie設定方法も案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたWindows向け通常インストールの概要：Python 3.11、MySQL、TA-Libの共有ライブラリとヘッダーを用意し、プロジェクトのルートで `python -m pip install -r requirements.txt` を実行する。続いて `database.py` のDBホスト、ユーザー、パスワード、ポート、文字セットを環境に合わせて設定する。READMEにはデータベース設定後のジョブ実行例として `python execute_daily_job.py` などが記載されている。

## 変更履歴

- 2026-12-22: 初回登録

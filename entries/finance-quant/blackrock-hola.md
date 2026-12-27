---
name: "HOLA"
genre: "finance-quant"
url: "https://github.com/blackrock/HOLA"
repo: "blackrock/HOLA"
license: "Apache-2.0"
stars: 57
language: "Rust"
created: "2022-02-11"
updated: "2026-12-22"
forks: 14
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 39
size_kb: 19758
archived: false
flags: ["unverified"]
risk_notes: "インストール手順は専用のrequirementsファイルとパッケージインデックスを指定しており、PyPI上の同名プロジェクトは作者のものではないとREADMEが注意している。READMEでは公開ビルドはrelease candidateと説明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hol_0x_/status/2137114105722880302"]
fetched_at: "2026-12-27T10:45:39.315805+00:00"
---

# HOLA

## 出来ること

- READMEによると、HOLAはブラックボックス最適化用のPythonライブラリで、Rustエンジンを備える。パラメータ空間と目的関数を指定し、ask/tellインターフェースで試行を進める。Pythonプロセス内での実行に加え、CLIサーバーとワーカーによる複数マシン実行、REST接続、リアルタイム監視や保存済みチェックポイントを閲覧するブラウザーダッシュボードを案内している。

## 目的・背景

- READMEは、単一パラメータのForrester関数を最小化する例を示し、既知の最小値付近を探索する標準ベンチマークとして説明している。READMEに記載された用途はブラックボックス最適化であり、金融市場の予測・売買機能は確認できない。

## 依存関係

- Pythonパッケージの利用を案内。READMEのインストール手順は専用requirementsファイルを使い、バージョンと各wheelのSHA-256を固定する。Python依存関係の詳細はREADME内の案内先を参照。

## 実行条件

- READMEに記載された事前ビルドwheelの対応環境はLinux、macOS、Windows、Python 3.10以降。分散実行ではHOLAサーバーとワーカーを起動し、ワーカーからユーザーのコマンドを実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、`Study`、`Space`、`Real`、`Minimize`を読み込み、連続パラメータ空間と最小化目的を定義する。目的関数を用意して`study.run(..., n_trials=50)`を実行し、`study.top_k(1)[0]`から最良試行のスコアとパラメータを取得する。インストールはREADME指定のハッシュ固定requirementsファイルを使う。

## 変更履歴

- 2026-12-27: 初回登録

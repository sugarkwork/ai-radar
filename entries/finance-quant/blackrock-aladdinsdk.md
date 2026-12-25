---
name: "AladdinSDK"
genre: "finance-quant"
url: "https://github.com/blackrock/aladdinsdk"
flags: ["unverified"]
risk_notes: "Aladdinの接続先と認証情報が必要。利用資格や料金の詳細は添付READMEでは確認できない。金融予測や取引成績を示す資料ではない。"
repo: "blackrock/aladdinsdk"
stars: 73
forks: 38
open_issues: 5
size_kb: 2092
language: "Python"
created: "2024-01-03"
updated: "2026-09-20"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2135956633935380598"]
fetched_at: "2026-12-25T02:34:59.817336+00:00"
---

# AladdinSDK

## 出来ること

- Aladdin APIとData Cloudへのアクセスを独自アプリに組み込める。追加プラグインでAPI機能を拡張でき、READMEは取引と投資調査のプラグインを例示している。

## 目的・背景

- Aladdinの機能を既存のアプリやシステムに統合し、環境ごとの設定変更を通じてコードを再利用しやすくすることを目的とする。

## 依存関係

- READMEはPython 3.9の仮想環境とaladdinsdkを指定する。設定管理にはDynaconfを使用する。asdk_plugin_trading、asdk_plugin_investment_researchは追加機能用の任意パッケージ。ローカル開発では認証情報管理にkeyringを推奨している。

## 実行条件

- defaultWebServerの指定が必須。認証方式はBasic AuthまたはOAuthで、Basic AuthではStudio UIで登録したAPIトークンを使用する。独自設定を使う場合はASDK_USER_CONFIG_FILEをaladdinsdkのimport前に設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.9の仮想環境でpip install aladdinsdkを実行する。設定ファイルの作成にはaladdinsdk-cliを起動し、表示される案内に従う。defaultWebServerと認証情報を設定し、必要ならASDK_USER_CONFIG_FILEに設定ファイルのパスを指定する。設定内容はaladdinsdk.config.print_current_user_config()で確認できる。

## 変更履歴

- 2026-12-25: 初回登録

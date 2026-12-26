---
name: "Deep Eye"
genre: "other"
url: "https://github.com/zakirkun/deep-eye"
license: "unknown"
repo: "zakirkun/deep-eye"
stars: 2984
forks: 573
open_issues: 18
size_kb: 2981
language: "Python"
created: "2025-10-15"
updated: "2026-12-21"
archived: false
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132982536666050880"]
fetched_at: "2026-12-26T06:54:47.738050+00:00"
---

# Deep Eye

## 出来ること

- 複数のAIプロバイダーを利用するペネトレーションテストツール。READMEは50+の脆弱性チェック、OpenAPI取り込み、技術スタックやWAFを考慮したペイロード生成、検出結果のトリアージ、レポート出力、コンプライアンス対応付け、スキャン差分・再テストを機能として挙げている。機能説明は公式READMEに基づくもので、独立した性能評価ではない。

## 目的・背景

- READMEでは、AIプロバイダーをオーケストレーションしてスキャンやレポート作成を行うツールとして説明されている。利用は所有するシステム、または明示的な書面許可を得たシステムに限るようREADMEが案内している。

## 依存関係

- Python 3.8以上と、AIプロバイダーのAPIキーまたはローカルのOLLAMAが必要。Playwrightはブラウザテスト等で任意、curl_cffiはTLS回避機能で任意。

## 実行条件

- Windowsでは`scripts/install.ps1`、Linux/macOSでは`scripts/install.sh`を使う手順がREADMEにある。手動導入では`requirements.txt`をインストールし、設定例をコピーしてAPIキー等を設定する。初回に設定がなければ対話式ウィザードが起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：`pip install -r requirements.txt`、`cp config/config.example.yaml config/config.yaml`の順に実行し、`config.yaml`を編集する。その後、`python deep_eye.py -u https://target.com`でスキャンを開始する。許可を得た対象だけに使用する。

## 変更履歴

- 2026-12-26: 初回登録

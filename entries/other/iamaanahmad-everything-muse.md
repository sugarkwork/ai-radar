---
name: "Everything Muse"
genre: "other"
url: "https://github.com/iamaanahmad/everything-muse"
repo: "iamaanahmad/everything-muse"
license: "MIT"
stars: 100
language: "unknown"
created: "2026-12-08"
updated: "2026-12-27"
forks: 19
open_issues: 1
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 104
archived: false
flags: ["unverified"]
risk_notes: "READMEは製品情報の変化を明記し、料金・提供地域・利用上限は再確認を促している。投稿にあるMuse Image APIの1枚0.01ドルという料金は、今回提供されたREADME本文では確認できない。記載された手順や機能の独立した実動作確認は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137170643187880371"]
fetched_at: "2026-12-28T02:41:53.909241+00:00"
---

# Everything Muse

## 出来ること

- Meta Muse、Muse Code、Meta Model API、Connector Platform、Chrome拡張、Personal Agent Protocol（Poppy）について、使い方、設定、開発者向けコード例、セキュリティ上の注意を参照できる。READMEには17本のガイドと10件のプロンプトが記載されている。

## 目的・背景

- Muse関連の製品や資料を区別して整理し、公式資料への出典を添えた独立コミュニティの案内を提供する。READMEはMetaの公式プロジェクトではないと明記し、公式出典の記載、コミュニティ報告、未確認情報を区別する方針を示している。

## 依存関係

- リポジトリのガイド閲覧に必要な依存関係はREADMEに記載なし。Muse CodeやMeta Model APIを利用する場合の個別条件は各ガイドを参照。

## 実行条件

- ガイド閲覧はリポジトリ上で可能。READMEのMuse CodeクイックスタートにはWindows用PowerShellインストールコマンドとmacOS/Linux用シェルコマンドが掲載されている。Model APIの例はAPIキーを環境変数に設定してPythonスクリプトを実行する手順を示す。各サービスの利用地域、アカウント条件、現行の料金や上限はREADMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 目的に合うREADME掲載ガイドを選ぶ。Muse CodeはOSに対応するインストールコマンドを実行し、`muse`でサインインしてワークスペースを信頼する。Model APIは`MODEL_API_KEY`を設定して`python examples/model-api/quickstart.py`を実行する。接続先サービスには、READMEの注意に従い最初は読み取り専用権限を使う。

## 変更履歴

- 2026-12-28: 初回登録

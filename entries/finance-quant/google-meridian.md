---
name: "Google Meridian"
genre: "finance-quant"
url: "https://github.com/google/meridian"
repo: "google/meridian"
license: "Apache-2.0"
stars: 2023
language: "Python"
created: "2024-01-31"
updated: "2026-12-22"
forks: 347
open_issues: 136
commits_30d: 33
commit_cadence: "daily"
commits_90d: 100
size_kb: 19272
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるAgent Skillsの同梱・5つのスキル・CSVからHTMLレポートやLooker Studio連携データを作成する手順、および処理前に人間へ確認する設計は、添付READMEでは確認できません。これらの主張は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/studio_yebisu/status/2137280950195384519"]
fetched_at: "2026-12-28T05:33:07.968284+00:00"
---

# Google Meridian

## 出来ること

- 集計データを用いてマーケティング施策やチャネルが売上などのKPIに与える影響を分析し、ROIの把握や今後の予算配分の検討に利用できます。地域単位のデータに対応し、全国単位のモデリングにも利用可能とREADMEにあります。

## 目的・背景

- マーケティング・ミックス・モデリング（MMM）を社内で構築・実行するためのフレームワークです。Cookieやユーザー単位の情報を使わず、非マーケティング要因も考慮してチャネルの影響を分析することを目的としています。

## 依存関係

- READMEは依存関係がpyproject.tomlで定義されると案内しています。個別の依存パッケージ一覧は添付READMEにありません。

## 実行条件

- Python 3.11〜3.13が必要です。GPU利用時はLinux、CUDAツールチェーンと対応GPUが必要で、macOSの公式GPUサポートはありません。READMEではT4 GPU・RAM 16 GBでのテストと、最低1 GPUの推奨を記載しています。CPU向けのインストール方法もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxでGPUを使う場合は `pip install --upgrade google-meridian[and-cuda]`、macOSまたはCPU利用の場合は `pip install --upgrade google-meridian` でPyPI版を導入します。READMEは新しい仮想環境でのインストールを推奨し、サンプルデータを使うGetting Started Colabを案内しています。

## 変更履歴

- 2026-12-28: 初回登録

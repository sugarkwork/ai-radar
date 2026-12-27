---
name: "Jevline"
genre: "agent-framework"
url: "https://github.com/tsale/jevline"
repo: "tsale/jevline"
license: "MIT"
stars: 60
language: "TypeScript"
created: "2026-10-06"
updated: "2026-12-22"
forks: 4
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 48
size_kb: 948
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・精度・料金の数値は作者が示した単一のWindowsホストの侵入データに対する結果で、独立検証は未確認。README自身も実験的で検証済み検知器ではないと説明しており、結果はアナリストの確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131381185901203889"]
fetched_at: "2026-12-27T18:04:16.356649+00:00"
---

# Jevline

## 出来ること

- ログ内で既知の悪性と確認済みのプロセス、アドレス、アカウント、ホストなどを起点に、プロセス間の関係やネットワーク接続、ログオン、Webリクエストをたどり、Jevに各対象が同一インシデントに関係するかを判定させます。関連すると判定された対象をさらに調べ、インシデントの構成要素、タイムライン、各要素が加わった経緯を出力します。READMEではJSON、NDJSON、CSV/TSV、プレーンテキストの入力と複数ログソースの併用を説明しています。

## 目的・背景

- 作者は、アナリストが悪性プロセスを確認した後に「ほかに何が関係しているか」を追う用途として説明しています。README掲載の評価例は、1台のWindowsホストから得た6日分のテレメトリを対象に、起点を単一プロセスとして実行したものです。作者の報告ではElastic Defendログ単独で攻撃チェーン41プロセス中33件を検出し、所要10秒、費用0.03ドル。これは作者による評価記述で、独立実測ではありません。

## 依存関係

- Jevの判定にはTypeSafeのAPIキーが必要です。Web版では作者提供のキーを使う選択肢もREADMEに記載されています。任意のナラティブ生成にはOpenRouterのAPIキーを利用します。

## 実行条件

- CLIはNode.js 22.18以上とAPIキーを使用し、READMEではインストール不要と説明されています。Web版は、作者提供キーの場合は最大2 MBのログをサーバーで処理し、自分のTypeSafeキーの場合はブラウザー内でログを処理するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI例では、リポジトリを取得して.env.exampleを.envにコピーし、TYPESAFE_API_KEYを設定します。`node engine/src/cli.ts inspect export.ndjson --find 2.8.exe`でログを確認し、`node engine/src/cli.ts analyze export.ndjson more-logs.csv --seed name:2.8.exe --context "Analyst-confirmed 2.8.exe execution on CLA-WS-214." --out runs/2.8`のように解析を実行します。seedはプロセスのほか、ip、domain、user、hostも指定できます。

## 変更履歴

- 2026-12-27: 初回登録

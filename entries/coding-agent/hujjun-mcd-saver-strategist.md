---
name: "mcd-saver-strategist（麦门省钱精算师）"
genre: "coding-agent"
url: "https://github.com/hujjun/mcd-saver-strategist"
repo: "hujjun/mcd-saver-strategist"
license: "MIT"
stars: 1145
language: "Python"
created: "2026-10-09"
updated: "2026-10-19"
forks: 90
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 8650
archived: false
flags: ["unverified"]
risk_notes: "README記載の価格例・機能・実測結果は作者の説明であり、独立検証していない。サンプルのメニュー価格・熱量・クーポンはデモ用スナップショットで、実際の利用可否や価格は店舗・アカウントの状態に依存する。MCP利用には麦当劳 MCP Token の申請・設定が必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/fhwofjow51260/status/2138614899903443012"]
fetched_at: "2026-12-31T21:10:21.966687+00:00"
---

# mcd-saver-strategist（麦门省钱精算师）

## 出来ること

- 麦当劳中国 MCP から取得するメニュー、価格、クーポン、栄養情報などを使い、注文条件に合う組合せを最適化するWorkBuddy向けSkill。READMEでは、最安・バランス・低カロリー・少待ちの4目標、予算・熱量制約、クーポンの実質節約額と機会費用の比較、凑单提案、複数人注文、外送時の配送料考慮を説明している。オンライン試算ページと、サンプルデータで動くCLIも掲載。

## 目的・背景

- メニュー、複数のクーポン、適用・併用条件を考慮した注文額の比較を支援する。READMEの説明では、データ取得を麦当劳 MCP、組合せ計算をPythonの決定的アルゴリズム、利用者への説明をWorkBuddy Agentが担当する。プロジェクトは麦当劳公式製品ではないと明記されている。

## 依存関係

- READMEによると、最適化スクリプトはPython標準ライブラリのみで動作し、ページ試算器は依存なし。MCP連携には麦当劳中国 MCP接続とToken設定が必要。WorkBuddyでのSkill利用を案内している。

## 実行条件

- READMEはPython 3.8以上と記載。CLIは内蔵サンプルデータでTokenなしに実行できる。実際のMCPデータ取得には、麦当劳 MCPオープンプラットフォームでTokenを取得し、WorkBuddyの接続設定に登録する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`skills/mcd-saver-strategist/`をWorkBuddyのユーザーSkillディレクトリへコピーする。実データを使う場合は麦当劳 MCP Tokenを取得して接続を設定する。Tokenなしで試す場合は、Skillの`scripts`ディレクトリで`python optimizer.py`を実行する。

## 変更履歴

- 2026-12-31: 初回登録

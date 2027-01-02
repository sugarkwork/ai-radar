---
name: "UnrealFabAssistant"
genre: "3d-motion"
url: "https://github.com/RyensX/UnrealFabAssistant"
repo: "RyensX/UnrealFabAssistant"
license: "GPL-3.0"
stars: 399
language: "JavaScript"
created: "2024-10-23"
updated: "2026-11-13"
forks: 39
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 60
archived: false
flags: ["unverified"]
risk_notes: "作者のREADMEではChromeでのみテスト済みとされています。作者による記述であり、独立した動作確認ではありません。READMEにはFabアカウントへのログインが必要とあります。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2138864739199361139"]
fetched_at: "2027-01-02T03:22:03.071620+00:00"
---

# UnrealFabAssistant

## 出来ること

- Fabの無料アセットをアカウントに入庫するスクリプトです。通常モードのほか、Quixel Megascansの無料アセットを個別に処理するモードがあります。READMEによると、Quixelモードは販売者の無料アセットの全結果ページを走査し、入庫済みの商品をスキップします。作者の説明であり、独立した効果検証はありません。

## 目的・背景

- READMEでは、定期的に実行して新しい無料リソースを入庫する用途として説明されています。

## 依存関係

- Tampermonkeyを使う方法、またはFabのページを開いてブラウザーの開発者ツールから実行する方法が記載されています。いずれもFabへのログインが必要です。

## 実行条件

- READMEの注意書きでは、コードはChromeでのみテスト済みで、Chromeの使用が推奨されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Fabにログインした状態で、Tampermonkeyの「从URL安装」からREADME記載のスクリプトURLをインストールしてFabを開き、画面右下の「Start work」を押します。Quixel Megascansだけを対象にする場合は「Add Quixel Megascans」を押します。別の方法として、Fab上で開発者ツールのConsoleを開き、README掲載のコードを実行できます。

## 変更履歴

- 2027-01-02: 初回登録

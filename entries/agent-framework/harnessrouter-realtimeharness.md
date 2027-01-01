---
name: "Realtime Harness"
genre: "agent-framework"
url: "https://github.com/HarnessRouter/RealtimeHarness"
repo: "HarnessRouter/RealtimeHarness"
license: "Apache-2.0"
stars: 20
language: "Python"
created: "2026-10-27"
updated: "2026-12-31"
forks: 4
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3842
archived: false
flags: ["unverified"]
risk_notes: "READMEのQuickstartはPython 3.11以上とプロバイダーキーを要求し、掲載手順はGemini Liveを例にしている。プロバイダー利用料や各モデルの利用条件は、添付READMEの範囲では確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RealMarvelX/status/2138864526296600818"]
fetched_at: "2027-01-01T13:43:58.309616+00:00"
---

# Realtime Harness

## 出来ること

- リアルタイム音声モデルを使った通話を仲介し、モデルの関数呼び出しをMCPサーバー上で実行する。通話中の発話、モデル応答、ツール呼び出しと結果、プロバイダーのusageをターンごとに記録するとREADMEは説明している。Gemini LiveとOpenAI realtime wire（Azure OpenAIまたはOpenAI）、WebSocketとWebRTCに対応すると記載。

## 目的・背景

- READMEによると、モデルが行う会話をプロダクト側で設定し、独自ツールを実行し、通話記録を保持するためのハーネス。

## 依存関係

- READMEのQuickstartではPython 3.11以上、Gemini Live用のプロバイダーキー、WebRTCおよびGemini extras付きwheelを使用する。

## 実行条件

- QuickstartはPython 3.11以上とGoogle AI Studioから取得するGemini APIキーを要求する。READMEにはAzure OpenAI/OpenAI realtime wireも記載されているが、各プロバイダーのキー取得条件や料金は添付内容から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGemini Live Quickstart: Python 3.12で仮想環境を作り、WebRTC/Gemini extras付きのv0.4.26 wheelをインストールする。`harness.yaml`にid・name・instructionsを設定し、`RTH_API_KEYS`と`GEMINI_API_KEY`を環境変数に設定して`rth serve --config harness.yaml --model gemini-3.8-live`を起動する。その後READMEのcurl例でテキストターンを送り、通話例ではリポジトリ内のfixture MCPサーバーと`examples/weather-desk.yaml`、`examples/device_ws.py`を使う。

## 変更履歴

- 2027-01-01: 初回登録

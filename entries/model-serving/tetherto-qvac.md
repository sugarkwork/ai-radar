---
name: "QVAC"
genre: "model-serving"
url: "https://github.com/tetherto/qvac"
repo: "tetherto/qvac"
license: "Apache-2.0"
stars: 1014
language: "TypeScript"
created: "2026-01-03"
updated: "2026-12-22"
forks: 197
open_issues: 109
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 359067
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるSDK 0.28のMolmoAct2・Diffusion Policy対応、TranscribePsy2、Qwen3-TTS、Hugging Faceの認証付きモデル、Qwen 4の会話機能は、添付READMEでは個別に確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/qvac/status/2135370266373128410"]
fetched_at: "2026-12-22T16:42:36.139995+00:00"
---

# QVAC

## 出来ること

- 公式READMEでは、Linux、macOS、Windows、Android、iOSでオープンモデルをローカル実行するSDK・モデルプロバイダーとして説明されている。JavaScript/TypeScript、Python、Kotlin、Swift向けSDKと、互換ツールから接続できるOpenAI互換HTTPサーバーを提供するとしている。対象モデルや機能の詳細な対応状況はREADME中のプラットフォーム対応資料を参照。

## 目的・背景

- READMEは、ローカルファーストのAIアプリやシステムを構築し、第三者のクラウドAPIなしでモデルを実行する用途を掲げている。オフライン実行やプライバシー上の利点はプロジェクト側の説明であり、個別環境での性能・プライバシー特性は確認していない。

## 依存関係

- JavaScriptの例はNode.jsとnpmを使い、`@qvac/sdk`をインストールする。Pythonの例はPython仮想環境と` tetherto-qvac-sdk`を使い、READMEではQVAC workerとBare runtimeを同梱しNode.js不要としている。Kotlinデスクトップ例にはgit、JDK 17、Node.js 22、Python 3、Android SDKおよび指定NDKが必要と記載されている。

## 実行条件

- READMEはLinux、macOS、Windows、Android、iOSを対象に挙げるが、SDKごとの対応プラットフォームは別資料を参照するよう案内している。JavaScript quickstartではNode.js、Python quickstartではPythonを使う。個別モデルのハードウェア要件や性能はREADMEの提示内容からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- JavaScript: `mkdir qvac-examples && cd qvac-examples`、`npm init -y && npm pkg set type=module`、`npm i @qvac/sdk`を実行し、README掲載のquickstart.js例で`loadModel`、`completion`、`unloadModel`を呼ぶ。`QVAC_CONFIG_PATH=./qvac.config.json node quickstart.js`で実行する。Python: 仮想環境を作成・有効化し、README記載のGitHub release assetsを指定したpipコマンドで`tetherto-qvac-sdk`を導入する。掲載例のquickstart.pyを保存して`python quickstart.py`で実行する。両例はモデルを取得して応答をストリーム出力する手順として記載されている。

## 変更履歴

- 2026-12-22: 初回登録

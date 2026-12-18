---
name: "OpenAmika"
genre: "agent-framework"
url: "https://github.com/zeekk0/OpenAmika"
repo: "zeekk0/OpenAmika"
license: "unknown"
stars: 876
language: "Python"
created: "2026-11-03"
updated: "2026-12-13"
forks: 123
open_issues: 2
commits_30d: 29
commit_cadence: "daily"
commits_90d: 100
size_kb: 5054
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順に沿った実機での導入・動作は独立に確認していません。OpenRouter利用時に何がPC外へ送信されるか、ローカルモードの通信条件、OpenRouterの料金・利用上限はこの資料の提示範囲だけでは独立に検証できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/dextune/status/2121868301890736566"]
fetched_at: "2026-12-18T01:20:42.773692+00:00"
---

# OpenAmika

## 出来ること

- READMEはOpenAmikaを、Live2Dキャラクターとの音声・テキスト会話と長期記憶を備えるデスクトップAIコンパニオンとして説明しています。OpenRouterまたはローカルOllamaモデルを使う構成が記載されています。READMEの説明によると、OpenRouter利用時は会話の文字起こし、必要な記憶、カメラの説明がPC外へ送信され、音声データとカメラ画像はPC内にとどまります。補助サービスなしの完全ローカルモードでは何も外部送信されないと著者は述べています。これらのプライバシー説明はREADME上の著者の記述です。

## 目的・背景

- READMEはOpenAmikaをMekaHimeのオープンソースAIコンパニオンと紹介しています。Windowsの段階的な導入ガイドと、Linux向けの実行条件・確認状況を掲載しています。

## 依存関係

- README記載のWindows導入ではPython 3.11、Git、約40 GBの空きディスク容量、NVIDIA RTX 20シリーズ以降・VRAM 8 GBのGPUが事前条件として示されています。セットアップでは約11 GB、音声・Live2Dモデルの準備では約5.5 GBをダウンロードすると記載されています。OpenRouterを使う手順にはアカウント、APIキー、プリペイドクレジットが必要です。

## 実行条件

- README記載のWindows条件はWindows 10または11、NVIDIA RTX 20シリーズ以降、VRAM 8 GB、空きディスク約40 GBです。Linuxはx86_64、glibc 2.28以降、NVIDIA GPUと最近のプロプライエタリドライバーが推奨され、GPUなしでは両セットアップに--cpuを渡す方法も記載されています。READMEによると、LinuxのCUDAビルドは未テストです。

対応言語: READMEのインターフェース対応言語として簡体字中国語、日本語、英語、ベトナム語、韓国語がリンク表示される。会話入力・出力の自然言語対応範囲はこのREADME抜粋からは確認できない。（出典: https://github.com/zeekk0/OpenAmika）
日本語対応: READMEには日本語版READMEへのリンクがある。会話機能で日本語を入出力できるかは、この資料の提示部分では確認できない。（出典: https://github.com/zeekk0/OpenAmika）

## 最短手順

- READMEのWindows向け手順: 1) Python 3.11とGitをインストールし、PythonのPATH追加を有効にする。2) PowerShellを通常権限で開いて作業ドライブへ移動する。3) `git clone https://github.com/zeekk0/OpenAmika.git` を実行し、`cd OpenAmika`。4) `powershell -ExecutionPolicy Bypass -File scripts\setup_windows.ps1` を実行する。5) `envs\brain\Scripts\python.exe scripts\setup_tts.py` を実行し、表示されたライセンスに同意する。6) `.[0mStart_OpenAmika.bat` を実行する。7) OpenRouterを使う場合はキーを取得し、初回設定画面へ入力する。READMEはOpenRouterがプリペイド式で、キーだけでは利用できないと説明しています。記載されたコマンドと所要時間はREADMEの手順であり、ここでは実行していません。

## 変更履歴

- 2026-12-18: 初回登録

---
name: "Lumine 2"
genre: "model-serving"
url: "https://huggingface.co/LumineResearch/Lumine2"
model: "LumineResearch/Lumine2"
license: "apache-2.0"
downloads: 13549
likes: 965
created: "2026-12-02"
updated: "2026-12-02"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:24:26.483029+00:00"
---

# Lumine 2

## 出来ること

- 公式モデルカードによると、画面を観察し、キーボード・マウス操作を出力するゲームエージェント。Qwen3.5-9Bを基盤とし、720pの画面を毎秒5回入力、200ミリ秒ごとに操作を出力する構成と説明されている。Adaptive Thinking（必要に応じて推論）とInstant（操作のみ）の2モードを備える。ゲームを長時間プレイした際の記憶管理にSASHを使う。これらの機能・性能説明およびゲームの進行実績は配布者の記述であり、独立した実測結果としては扱わない。

## 目的・背景

- 配布者は、長時間にわたるゲーム操作と、学習時に見ていないゲームへの対応を目指した汎用ゲームエージェントとして説明している。モデルカードには、Cyberpunk 2077などの進行実績や35タイトルでの評価が記されているが、これは配布者による報告。

## 収録ファイル

- 対象のHugging FaceモデルリポジトリにはSafetensors形式のモデル重みが掲載され、モデルカードはApache License 2.0を示す。公式GitHub READMEは、別途サーバー、Windowsクライアント、学習データも公開していると説明する。ここでの登録対象は指定されたモデルリポジトリ。

## 実行条件

- 公式READMEの記載では、サーバーはLinux x86_64（Ubuntu 22.04/24.04またはWSL2）またはネイティブWindows x64、Python 3.13、対応するNVIDIA GPUが必要。Linux/WSL2ではCUDA 13.0/13.3、VRAMは最低16 GB・24 GB以上推奨。クライアントはWindows 10/11とPython 3.10以降に対応し、Linuxクライアントは実験的対応。配布者が動作確認済みとするGPUはRTX 5090とH100。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順概要：1) 公式GitHubリポジトリを取得し、Hugging FaceからLumine2の重みを用意する。2) Linux/WSL2のserverディレクトリで bash install.sh を実行し、続けて bash start.sh --idle-reset-secs 3600 でサーバーを起動する。3) Windowsのclientディレクトリで powershell -ExecutionPolicy Bypass -File .\install.ps1 を実行する。4) ゲームを起動し、MODEL_API_URLをサーバーの /v1/chat/completions に設定して、クライアントのrun.pyにゲーム実行ファイル名、ゲーム用プロンプト名、指示文を渡す。READMEには1080p、Windows表示倍率100%、ポインター精度の強化をオフにする等の推奨設定も記載されている。クライアントはOSレベルのキー・マウス入力を行い、ゲーム画面内に操作が限定されないため、READMEは専用PCまたはVMでの監視実行を勧めている。

## 変更履歴

- 2026-12-15: 初回登録

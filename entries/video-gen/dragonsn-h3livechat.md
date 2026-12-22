---
name: "H3LiveChat"
genre: "video-gen"
url: "https://github.com/dragonsn/H3LiveChat"
repo: "dragonsn/H3LiveChat"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-12-19"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 42878
archived: false
flags: ["unverified"]
risk_notes: "READMEによると公開Tela 0.5.19にはanchor・split用バイナリが含まれず、latent handoffには非公開フォークが必要。元投稿の推論エンジンへの短縮URLの転送先は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134977201065824482"]
fetched_at: "2026-12-21T12:33:43.093009+00:00"
---

# H3LiveChat

## 出来ること

- READMEでは、テキストやマイク入力で動画アバターと対話し、LLMが台詞と場面指示を作り、MiniMax H3が映像と音声をローカル生成すると説明されている。既定は384×640、4ステップ。

## 目的・背景

- 架空のAI生成演技を通じてリアルタイム動画アバターを研究するプロジェクト。従来UIは /、v2は /v2/。

## 依存関係

- Python 3.11、Tela 0.5.19、MiniMax H3拡散モデル、4ステップLoRA、映像・音声VAE、Qwen3-VLエンコーダー、参照画像。音声入力にはSenseVoice CPU ASRとSilero VADを使用。Qwen3-ASRは任意。ローカルLLMを選ぶ場合はGGUFも必要。

## 実行条件

- Windows x64、PowerShell、対応ドライバー搭載NVIDIA GPU。nvidia-smi、curl.exe、libx264とAAC対応FFmpegをPATHに設定。起動前のGPU 0空きVRAM検査は10,240 MiBを要求。CPU affinityの既定条件は物理8コアで、小規模環境ではH3_CPU_PARTITION=0を設定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いリポジトリ直下で python -m venv .venv を実行し、.\.venv\Scripts\python.exe -m pip install -r requirements.txt で依存を導入する。runtime/modelsを作成し scripts/setup_independent_asr.py を仮想環境のPythonで実行する。.envがなければ .env.example をコピーする。READMEの表に従いモデルを配置し、scripts/start.ps1 のCOMFYUI_MODELS、Tela実行ファイル、H3_CHECKPOINT、LoRAのパスを調整する。LLMを1つ設定する。公開Telaを使う場合はH3_HANDOFF=offを維持する。

## 変更履歴

- 2026-12-22: 初回登録

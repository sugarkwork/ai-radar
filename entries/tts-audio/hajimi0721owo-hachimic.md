---
name: "HachiMic（哈基麦）"
genre: "tts-audio"
url: "https://github.com/Hajimi0721owo/HachiMic"
flags: ["unverified"]
risk_notes: "Apache-2.0は独自コードに適用。参考音声には別の利用条件があり、音色販売・有料合成・代配には書面同意が必要。Windows 11一般事務用PCのCPU速度、Windows 1.7B、他のGPU、完全なオンライン初回インストール、実マイク・スピーカーの体験はREADMEで検証待ちとされる。"
repo: "Hajimi0721owo/HachiMic"
stars: 89
forks: 2
open_issues: 0
size_kb: 9894
language: "Python"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134852336262738048"]
fetched_at: "2026-12-21T07:24:43.510637+00:00"
---

# HachiMic（哈基麦）

## 出来ること

- Web画面でプリセット音声による合成や、許諾済みの3〜20秒の単一話者録音を使った音色複製を行う。各文に2候補を生成してA/B試聴し、変更した文だけ再合成できる。全体WAV、分句音声、SRT、脚本を出力する。ローカルAgentとの音声対話にも接続できる。

## 目的・背景

- 長いナレーションの読み方を文単位で比較・修正する用途。READMEによれば合成と聞き取りはローカルで実行される。Agent対話では送信を確認したテキストがクラウドモデルに渡る場合がある。

## 依存関係

- MacではMLX 1.7B（モデル約4.54 GB）、WindowsではCPUまたはCUDA 0.6B（モデル約2.52 GB）を使用。実行環境の容量は別途必要。聞き取りを追加する場合は約240 MBのモデルが必要。直接Web配音する場合はAIアカウントやAPIキーは不要。

## 実行条件

- Apple Silicon Mac、Windows 11 x64（プレビュー版）。Intel MacとWindows ARMは未対応とREADMEに明記。作者はApple M5 16 GB、Windows Server 2025 x64、Windows 11 RTX 3060 Laptop 6 GiBでそれぞれ一部機能を検証したと報告している。Agentとの継続対話にはローカルコマンド実行と返信待機の権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ソース全体を展開。Macでは「安装声音工作室.command」、Windowsでは voice.cmd を開く。
2. Macの端末では ./voice plan、./voice doctor、./voice setup、./voice open の順で実行できる。聞き取りも導入する場合は --with-asr を選択する。
3. Web画面の「文字配音」で「预设音色1-哈基米」を選び、文を入力して「生成配音」を押す。
4. docs/example.json を読み込み、各文のA/B候補を試聴する。修正した文だけ再生成し、「音频与字幕」から出力する。
5. 終了時は ./voice stop または .\voice.cmd stop を実行する。

## 変更履歴

- 2026-12-22: 初回登録

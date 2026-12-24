---
name: "AURA 2.0"
genre: "agent-framework"
url: "https://github.com/aurateam2026/Aura2.0"
repo: "aurateam2026/Aura2.0"
license: "Apache-2.0"
stars: 49
language: "Python"
created: "2026-11-16"
updated: "2026-11-20"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 48225
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載の検証構成はLinux x86_64、80 GBアクセラレータ2基（または単一基用構成）に限られる。他のアクセラレータでの互換性・メモリ要件は別途確認が必要。単一基構成の詳細な検証状況は提示されたREADME抜粋では確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Machinedelusion/status/2123177679679615063"]
fetched_at: "2026-12-24T10:20:52.242435+00:00"
---

# AURA 2.0

## 出来ること

- READMEは、連続したカメラ映像を受け取り、応答するタイミングを判断し、ストリーミング音声で返答する構成を説明している。ブラウザー画面、ツール実行機能、デプロイスクリプトを含む。利用者は映像について質問し、画面上に描画する操作もできる。これらはREADMEの説明に基づく機能で、独立した実機検証はしていない。

## 目的・背景

- READMEの見出しは「Beyond Answering: Learning to Speak First and Act in Streaming Video」。質問への回答に加え、ストリーミング映像を見て自発的に発話・行動するシステムとして説明されている。

## 依存関係

- READMEには、vLLM 0.33の固定wheelとリポジトリ同梱のvLLM-Omniコードを組み合わせて使うとある。AURA 2.0またはBF8のチェックポイントが必要。ASRとTTSにはQwen3-ASR-1.7BとQwen3-TTS-12Hz-1.7B-CustomVoiceを使用し、初回起動時に自動取得できる。Qwen3-VL-8B-Instructは任意のメモリ要約用で、既定では無効。

## 実行条件

- READMEに記載された検証環境はLinux x86_64、開発環境Ubuntu 22.04、80 GBアクセラレータ2基（AURA用とASR/TTS用に各1基）。単一基用の80 GB構成も用意されている。最低50 GBの空きディスク、対応するアクセラレータドライバとランタイム、bash・git・curl・python3が必要。セットアップスクリプトはuvとPython 3.12を導入する。モデル・パッケージの取得にはネットワークが必要。ブラウザーでカメラ・マイクを利用するにはHTTPSまたはlocalhostが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、AURAチェックポイントの絶対パスをAURA_CKPTに設定して、python3 deploy/lib/check_ckpt.py "$AURA_CKPT" で確認する。2基構成では bash deploy/aura.sh up --aura "$AURA_CKPT" --gpus 0,1 --speaker Serena、単一基構成では --gpus 0 を指定して起動する。初回は環境・カーネルのセットアップ、ASR/TTSモデル取得、設定生成、バックエンドとゲートウェイの起動、簡易動作確認が行われる。詳細な接続手順はREADMEを参照。

## 変更履歴

- 2026-12-24: 初回登録

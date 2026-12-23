---
name: "Mantella"
genre: "agent-framework"
url: "https://github.com/art-from-the-machine/Mantella"
repo: "art-from-the-machine/Mantella"
license: "AGPL-3.0"
stars: 432
language: "Python"
created: "2023-07-30"
updated: "2026-07-16"
forks: 113
open_issues: 119
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 51153
archived: false
flags: ["unverified"]
risk_notes: "READMEはこの開発版について「prone to error」「not recommended for general use」と説明している。安定版としてNexus Modsの配布先を案内しているが、ここでは開発版リポジトリを対象としている。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Maxdkhye/status/2135689667119108135"]
fetched_at: "2026-12-23T14:38:14.891625+00:00"
---

# Mantella

## 出来ること

- 公式READMEによると、MantellaはSkyrimとFallout 4のNPCと自然な音声対話を行うためのMOD。音声認識、LLM、音声合成を組み合わせる。投稿にある長期記憶やセーブ間記憶の機能は、添付READMEでは確認できない。

## 目的・背景

- ゲーム内NPCとの音声対話を実現し、NPCにAIを使って命を吹き込むことを掲げている。これはREADMEの説明であり、独立した実機検証結果ではない。

## 依存関係

- READMEに記載された音声認識の選択肢はMoonshineまたはWhisper、音声合成の選択肢はPiper、xVASynthまたはXTTS。LLMも使用する。個別のモデルやサービスの要件はREADMEの記載範囲では特定できない。

## 実行条件

- 開発版のセットアップ手順ではPython 3.11を要求している。READMEは開発版についてエラーが起きやすく、一般利用には推奨しないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の開発版セットアップ手順：1. リポジトリをクローンする。2. コンソールで `py -3.11 -m venv MantellaEnv` を実行して仮想環境を作る。3. ` .\MantellaEnv\Scripts\Activate` を実行して環境を有効化する（READMEのコマンド表記は ` .` の前に空白なし）。4. `pip install -r requirements.txt` を実行する。5. `GPT_SECRET_KEY.txt` を作成し、秘密鍵を記入する。6. `config.ini` にパスなどの設定を行う。7. 親ディレクトリで `main.py` を実行する。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Bayan"
genre: "tts-audio"
url: "https://github.com/Amawawdeh/bayan-arabic-tts"
flags: ["unverified"]
risk_notes: "作者報告の評価は合成前の音素計画を対象とし、母語話者による音声評価は未実施。隣接文の手掛かりが必要な曖昧語ペアでは16組中1組のみ両方正解とREADMEに記載。実用上の再現性は独立確認していない。"
repo: "Amawawdeh/bayan-arabic-tts"
stars: 9
forks: 0
open_issues: 0
size_kb: 2178
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137496661194580268"]
fetched_at: "2026-12-28T15:16:11.649928+00:00"
---

# Bayan

## 出来ること

- 無母音記号のアラビア語テキストについて、複数の候補読みと文脈を組み合わせて母音を選び、合成音声で読み上げるローカル実験ツール。READMEによると、現状は現代標準アラビア語向けで、朗誦やタジュウィード用途には不適。

## 目的・背景

- アラビア語では同じ綴りでも母音によって意味や読みが変わる場合がある。Bayanは、音声合成の前に文脈に沿った母音を選ぶことを試みる。README掲載の評価では、6本のナレーション用スクリプトの音素計画でCATT-EOより単語単位の読み間違いが少なかったと作者が報告している。この値は合成音声の聴取評価ではなく、評価用の正解データも母語話者レビュー待ち。

## 依存関係

- README記載の実行環境ではPython 3.11、uv、PATH上の最近のllama.cpp（llama-server）が必要。モデルファイル用に約5.9 GBが必要。

## 実行条件

- 作者がテストした環境はApple silicon上のPython 3.11。READMEにはmacOS向けHomebrewのセットアップ手順が掲載されている。モデル導入後の推論はローカルで行い、アプリは127.0.0.1にバインドする。入力テキスト、プロンプト、生成音声が.cache/、runs/、results/以下に平文保存される場合があるため、READMEはこれらのフォルダーを非公開に保つよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのmacOS向け手順：`brew install uv llama.cpp`、`git clone https://github.com/Amawawdeh/bayan-arabic-tts.git`、`cd bayan-arabic-tts`、`uv venv --python 3.11 .venv`、`source .venv/bin/activate`、`uv pip install -r requirements.txt`、`python tools/fetch_models.py`、`python -m bayan.play --open`。画面で現代標準アラビア語を1行に1文ずつ入力する。

## 変更履歴

- 2026-12-28: 初回登録

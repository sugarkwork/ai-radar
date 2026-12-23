---
name: "Weekend Tinker Starter"
genre: "coding-agent"
url: "https://github.com/timkosters/weekend-tinker-starter"
repo: "timkosters/weekend-tinker-starter"
license: "MIT"
stars: 11
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 28
archived: false
flags: ["unverified"]
risk_notes: "README記載の費用・所要時間・スタイル再現や評価結果は独立検証されていない。費用は2026年12月時点の概算とされ、現在のTinker料金を確認するようREADMEが案内している。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135517001569411079"]
fetched_at: "2026-12-23T01:23:54.302633+00:00"
---

# Weekend Tinker Starter

## 出来ること

- READMEでは、Thinking Machines LabのTinker Python APIを使い、手元のMarkdown・テキスト文章から文章モデルをLoRAで教師あり微調整し、続けてDPOで選好調整するスターターキットと説明している。データ準備、学習、スタイル指標とコピー重複チェック、ローカルのブラインドA/B評価用Webサーバーのスクリプトを含む。

## 目的・背景

- 作者は、分散学習やGPUクラスターを用意せずに個人の文章スタイルに合わせたモデルを試せる週末向けテンプレートとして紹介している。README記載の費用や所要時間、スタイル適合の効果は作者側の説明・概算であり、独立した実測結果ではない。

## 依存関係

- README記載の要件はPython 3.11以上、Tinker APIキー、データ準備時に使うGemini APIキー。依存パッケージはrequirements.txtからインストールする手順だが、個別の依存バージョンはREADME本文には記載されていない。文章データの一部はGemini APIへ送られ、整形済み学習例はTinker APIへ送られると説明されている。

## 実行条件

- 初回セットアップは約15〜20分、複数GBのPyTorchダウンロードが見込まれるとREADMEにある。Tinkerでの学習にはTinker APIキーが必要。データ準備ではGemini APIキーを使い、READMEにはプライベートな文章には有料Gemini APIキーを使うよう記載されている。OS別の対応状況はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11以上で仮想環境を作り、`pip install -r requirements.txt`を実行する。`.env.example`を`.env`へコピーし、`TINKER_API_KEY`と`GEMINI_API_KEY`を設定する。
2. 自分が書いた`.md`または`.txt`を`data/my_writing/`へ置く。
3. `python scripts/01_prepare_dataset.py --input-dir data/my_writing`でデータを準備する。
4. README例の`python scripts/02_train_tinker_sft_dpo.py --base-model thinkingmachines/Inkling-2-Small --run-tag my_voice_v1 --rank 32 --sft-epochs 2 --dpo-epochs 1 --max-usd 10.0`で学習する。
5. `python scripts/03_blind_arena_server.py`を起動し、README記載のローカルURLをブラウザーで開いて比較する。
READMEは学習前に設定と予想費用を確認するようCoding Agentへ指示する手順も案内している。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Articulate Anything"
genre: "3d-motion"
url: "https://github.com/vlongle/articulate-anything"
repo: "vlongle/articulate-anything"
license: "unknown"
stars: 234
language: "HTML"
created: "2024-12-10"
updated: "2025-07-08"
forks: 23
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 75432
archived: false
flags: ["unverified"]
risk_notes: "READMEのバッジはMIT Licenseと表示していますが、ライセンス本文は提供された資料に含まれていません。適用条件は未確認です。README記載の機能・手順について、独立した実機検証はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138274407936041149"]
fetched_at: "2026-12-31T19:04:27.068805+00:00"
---

# Articulate Anything

## 出来ること

- テキスト説明、画像、動画、PartNet-Mobilityデータセットから3Dオブジェクトを関節付けするためのシステム。READMEはHydraによる設定管理と、反復中に自己修正・改善するactor-critic方式も説明しています。

## 目的・背景

- READMEでは、Vision-Language Foundation Modelを用いた関節付きオブジェクトの自動モデリングシステムとして紹介されています。論文表記はICLR 2025です。

## 依存関係

- READMEの導入手順はPython 3.9のconda環境を作成し、`pip install -e .`を実行します。利用するモデルとしてGoogle Gemini、OpenAI GPT、Anthropic Claudeを挙げ、各サービスのAPIキーを環境変数に設定する手順があります。

## 実行条件

- READMEに記載された例では、各モデルサービスのAPIキーが必要です。PartNet-Mobility関連の手順ではデータセットのダウンロードまたはREADME記載の前処理済みデータセットを使います。対応OS、必要なGPU・メモリ等の条件は提供されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneしてPython 3.9のconda環境を作成し、`pip install -e .`を実行します。APIキーを環境変数に設定した後、`python articulate.py modality=text prompt="suitcase with a retractable handle" out_dir=results`のように実行します。対話デモはREADME記載の手順でデータセットを前処理してから`python gradio_app.py`を起動します。

## 変更履歴

- 2026-12-31: 初回登録

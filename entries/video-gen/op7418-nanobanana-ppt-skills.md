---
name: "NanoBanana PPT Skills"
genre: "video-gen"
url: "https://github.com/op7418/NanoBanana-PPT-Skills"
repo: "op7418/NanoBanana-PPT-Skills"
license: "unknown"
stars: 3458
language: "Python"
created: "2026-01-09"
updated: "2026-01-19"
forks: 355
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2757
archived: false
flags: ["unverified"]
risk_notes: "README上のライセンス表示はMITだが、取得済み資料にはライセンス本文がなく、利用条件の確認は未完了。2K生成時間などの性能記述は作者の説明で、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133430937606094962"]
fetched_at: "2026-12-25T10:04:31.161085+00:00"
---

# NanoBanana PPT Skills

## 出来ること

- READMEによると、文書から要点とスライド構成を作り、Nano Banana Pro（Gemini 3 Pro Image Preview）でスライド画像を生成する。可灵 AIでページ間の転場動画を生成し、動画と静止画像を混ぜたインタラクティブ再生や、FFmpegを使った全体動画の合成もできると説明されている。これらはREADMEに記載された機能説明で、独立検証はされていない。

## 目的・背景

- 文書分析からスライド画像生成、転場動画の作成、再生・動画書き出しまでを扱うPPT生成ワークフローを提供する。READMEは、Claude Code Skillとしての対話利用と、Pythonスクリプトによる独立実行の両方を案内している。

## 依存関係

- README記載のPythonパッケージは `google-genai` と `pillow`。`.env` の利用には `python-dotenv` も案内されている。動画機能にはFFmpegが必要。画像生成用のGoogle AI APIキーは必須、転場動画用の可灵 AIキーは任意とされる。

## 実行条件

- READMEはPython 3.8以上と記載。手順ではPython仮想環境を作成し、依存パッケージをインストールして `.env` または環境変数にAPIキーを設定する。インストール確認例は `python3 generate_ppt.py --help`。動画機能を使う場合はFFmpegを導入する。READMEにはOS別のFFmpeg導入例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneしてPython仮想環境を作る。2. `pip install google-genai pillow`（`.env`を使う場合は `python-dotenv` も）を実行する。3. Google AI APIキーを設定し、動画機能を使う場合は可灵 AIキーとFFmpegも準備する。4. スライド計画JSONを作り、`python3 generate_ppt.py --plan my_slides_plan.json --style styles/gradient-glass.md --resolution 2K` を実行する。動画化は生成済み画像と転場プロンプトを用意し、`generate_ppt_video.py` を実行する。

## 変更履歴

- 2026-12-25: 初回登録

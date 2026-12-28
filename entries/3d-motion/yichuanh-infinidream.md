---
name: "InfiniDream"
genre: "3d-motion"
url: "https://github.com/yichuanH/InfiniDream"
repo: "yichuanH/InfiniDream"
license: "BSD-3-Clause"
stars: 54
language: "Python"
created: "2026-10-15"
updated: "2026-10-23"
forks: 2
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 56294
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行条件はLinux＋NVIDIA GPU（RTX 4090でテスト）、Python 3.11、Infinigen v1.19.0と独自パッチ、Claude APIキー等を含む。再現性や別環境での動作は独立確認していない。README本文は提示範囲がOptions summaryの途中で終わっており、後続の記述は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130912903100330329"]
fetched_at: "2026-12-28T04:41:09.334267+00:00"
---

# InfiniDream

## 出来ること

- 単一のテキスト指示から手続き型コードを編集し、3Dシーンを生成するパイプライン。READMEによると、オブジェクトを順次計画・生成・配置し、シードを変えて別の世界を生成できる。生成動画・静止画・編集計画・アセットコードを出力する。これらの機能説明はリポジトリ作者による記述で、独立した動作検証ではない。

## 目的・背景

- 既存の手続き型生成器Infinigenを基盤に、VLMが関連コードを編集して新しいオブジェクトやシーンを作る構成。READMEは、幾何形状を直接生成する代わりに手続き型コードを編集することで、後からパラメータを変えたりシードを変えて再生成したりできると説明している。

## 依存関係

- README記載の主な依存は、Infinigen v1.19.0への固定と独自パッチ、Python 3.11のconda環境、LinuxとNVIDIA GPU、Claude APIキー、Node.js 18以上とClaude Code CLI。参照画像にはGemini API、画像を返すOpenAI互換エンドポイント、またはローカルのZ-Image-Turboを選択できる。動画出力にはffmpegが必要。

## 実行条件

- 作者の記載ではRTX 4090（24 GB）、driver 580、CUDA 12/13でテスト。基準シーンの生成はGPU 1台で20〜60分、プロンプト編集は同じく1〜4時間（大半はアセット生成）。ディスク使用量は基準シーンあたり2〜7 GB、パイプライン実行あたり5〜40 GBとされる。実行時間・環境条件はREADME上の記述であり、独立測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、`conda env create -f environment.yml`でPython 3.11環境を作成して有効化する。2. Infinigenを取得してv1.19.0に固定し、README指定の`infinigen.patch`と設定ファイルを適用して、`pip install -e ".[terrain,vis]"`を実行する。3. Claude Code CLIを導入し、`.env`に`CLAUDE_API_KEY`と任意の参照画像プロバイダー用キーを設定する。4. `bash scripts/check_setup.sh`で設定を確認する。5. `bash scripts/build_scene.sh plain 0`で基準シーンを作り、`bash scripts/run_case.sh my_first_case plain 0 "Replace all trees with golden ginkgo trees and add four alpacas."`のように編集を実行する。コマンドと手順はREADME記載。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Blender LLM Autoresearch Pipeline"
genre: "3d-motion"
url: "https://github.com/liamlaverty/blender-llm-pipeline"
repo: "liamlaverty/blender-llm-pipeline"
license: "unknown"
stars: 0
language: "Python"
created: "2026-08-12"
updated: "2026-12-11"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 51
size_kb: 59456
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得内容が途中で切れており、リポジトリのライセンスや素材の利用条件は確認できない。READMEにある生成例や機能説明は作者の記述で、独立した実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133290818136092965"]
fetched_at: "2026-12-25T17:52:17.429268+00:00"
---

# Blender LLM Autoresearch Pipeline

## 出来ること

- BlenderとLLMを使い、ゲーム用アセットを作成して2Dスプライトとしてレンダリングする。READMEでは現状の出力を、セルシェーディングのディメトリック表示と説明している。アセットはPythonファイルで形状を記述し、共通ハーネスがカメラ、照明、レンダー設定、アウトライン、4方向ビュー、コンタクトシート、`.blend`を扱う。

## 目的・背景

- autoresearchに着想を得た反復制作パイプライン。人がブリーフとセットのルールを用意し、LLMがアセットファイルを書き、Blenderでレンダリングした結果を選択・判定・人がレビューして改善する流れがREADMEに記載されている。

## 依存関係

- README記載のエンドツーエンド実行要件はDocker Desktopと、ビルド済みのBlender 5.2.3イメージ。LLMはLM Studio経由のローカルモデル、またはAnthropic API互換エンドポイントを利用すると説明されている。テスト実行にはホスト側のPython 3.9以上、pytest、numpy、Pillowが必要。

## 実行条件

- READMEではレンダーをDocker内で実行し、Blenderはコンテナ内のものを使用すると説明している。通常のPythonから `python scripts/harness/runner.py --asset workspace/toon_house.py --quality fast` を実行する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`research/briefs/<set>/`にオブジェクトごとのMarkdownブリーフと`_set.json`を用意し、`python -m research.briefs check research/briefs/<set>`で確認、`research/configs/`に設定を追加して `research.experiment run <config> --rewriter research.rewriter:make` を実行する。その後 `research.score` で選択・判定し、候補をエクスポートして人がレビュー、承認後に `research.export.pack` で出力する。単体アセットのレンダー例は「実行条件」を参照。

## 変更履歴

- 2026-12-25: 初回登録

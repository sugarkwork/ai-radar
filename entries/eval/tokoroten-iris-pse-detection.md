---
name: "IRIS-PSE-Detection"
genre: "eval"
url: "https://github.com/tokoroten/iris-pse-detection"
repo: "tokoroten/iris-pse-detection"
license: "MIT"
stars: 5
language: "Python"
created: "2026-01-22"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 26
commit_cadence: "daily"
commits_90d: 26
size_kb: 454
archived: false
flags: ["unverified"]
risk_notes: "作者は、元のC++実装との差が閾値付近で生じる場合があること、規格適合の認証・検証はないこと、精度や適合性を保証しないことを記載。単独で安全性を保証する用途には使わず、適切な専門家への相談と本番前の検証を推奨している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tokoroten/status/2132786155796275543"]
fetched_at: "2026-12-26T09:48:20.014538+00:00"
---

# IRIS-PSE-Detection

## 出来ること

- 動画を解析し、光感受性発作の誘因となり得る点滅パターンを検出する。READMEには輝度フラッシュ検出、赤色飽和フラッシュ検出、1秒スライディングウィンドウによる遷移追跡、4秒以上の拡張失敗検出、任意のパターン検出が記載されている。

## 目的・背景

- Electronic ArtsのIRISライブラリをPythonへ移植したもの。READMEによると、検出ロジックと既定しきい値は元実装に従い、公開されているガイドラインに基づくとEAが説明している。元投稿者はAI生成の動画やゲームのチェック用途を紹介している。

## 依存関係

- READMEの開発セットアップ手順は`uv sync`。具体的な依存パッケージ一覧は添付READMEに記載がない。

## 実行条件

- Pythonパッケージとして`pip install iris-pse-detection`でインストールし、`iris video.mp4`でCLI実行できる。Python APIでは`VideoAnalyser`と`Configuration`を使用する。OSや必要なPython版は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install iris-pse-detection`の後、`iris video.mp4`を実行する。Pythonから使う場合は`Configuration()`を作り、`VideoAnalyser(config).analyse_video("video.mp4")`で解析して`overall_result`を参照する。

## 変更履歴

- 2026-12-26: 初回登録

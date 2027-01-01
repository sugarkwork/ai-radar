---
name: "LLM2Jev"
genre: "agent-framework"
url: "https://github.com/Yinsongxu/LLM2Jev"
repo: "Yinsongxu/LLM2Jev"
flags: ["unverified"]
risk_notes: "投稿はテキスト・画像への分類、評価、行動選択を紹介している。READMEではChoice、Score、Noulがprefillのみでスコアを読み取り、Boxは画像座標を生成すると説明されている。実用性や投稿にある効果は独立検証されていない。"
stars: 504
forks: 55
open_issues: 0
size_kb: 7626
language: "Python"
created: "2026-09-19"
updated: "2026-10-16"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137904187614646449"]
fetched_at: "2027-01-01T00:02:00.210753+00:00"
---

# LLM2Jev

## 出来ること

- 既存のLLM/MLLMの重みを使い、テキストや画像に基づく分類、評価、行動選択を行う。READMEはChoice、Score、Noul、Boxの4種類を説明し、Choice/Score/Noulはprefillのみで判定確率やスコアを得て、Boxは画像内の対象の正規化座標を生成するとしている。

## 目的・背景

- 追加学習なしでモデルにJev風の意思決定機能を持たせる独立したオープンソースプロジェクト。JevまたはTypeSafeとの提携・推奨関係はないとREADMEに記載されている。

## 依存関係

- READMEのクイックスタートはuvでSGLang追加依存関係を導入する例。READMEはSGLang、Transformers、Apple Silicon向けMLXバックエンドを挙げている。

## 実行条件

- READMEのクイックスタートはLinuxと対応NVIDIA GPUでSGLangサービスを起動する例。Python 3.12以上と記載されている。READMEはMLXをApple Silicon向けとしている。各バックエンドの詳細な環境要件はインストール資料を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のSGLang例: リポジトリをcloneし、`uv sync --extra sglang`を実行して仮想環境を有効化する。続いて`llm2jev-serve --backend sglang --model-path /path/to/model --served-model-name local-model --host 127.0.0.1 --port 30000`でサービスを起動し、別の端末からPython SDK互換の`Client`で`systemone.create()`を呼び出す。`/path/to/model`はSGLang対応モデルのディレクトリに置き換える。

## 変更履歴

- 2027-01-01: 初回登録

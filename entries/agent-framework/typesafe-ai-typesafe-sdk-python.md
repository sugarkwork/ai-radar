---
name: "TypeSafe AI Python SDK"
genre: "agent-framework"
url: "https://github.com/typesafe-ai/typesafe-sdk-python"
repo: "typesafe-ai/typesafe-sdk-python"
license: "MIT"
stars: 321
language: "Python"
created: "2026-09-04"
updated: "2026-11-25"
forks: 59
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 319
archived: false
flags: ["unverified"]
risk_notes: "投稿者の「最大400倍安い」という費用比較は、READMEで料金・比較条件を確認できないため未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124821696972570672"]
fetched_at: "2026-12-27T12:15:41.451535+00:00"
---

# TypeSafe AI Python SDK

## 出来ること

- TypeSafe AI向けPython SDK。READMEの例では、問い合わせ文をstateに渡し、選択肢と判定基準を定義した質問を`system_one`に渡して、分類結果を取得する。投稿者はルーティングや採点、二択判断などの軽量な判断に使えると紹介しているが、費用や性能の比較はREADMEから確認できない。

## 目的・背景

- 投稿者は、LLMによる文章生成と、Jevによる判断、コードによる実行を分ける構成を提案し、判断処理の費用を抑えられると主張している。費用削減率は投稿者の説明であり、READMEで比較条件や根拠は確認できない。

## 依存関係

- READMEに記載された追加機能は任意のextrasで提供される。`http2`はHTTP/2対応、`pil`はPillow画像の送信、`zstd`はPython 3.13以前でのリクエスト本文圧縮に関するもの。

## 実行条件

- READMEは`uv add typesafe-sdk`でのインストールを案内し、利用前に`TYPESAFE_API_KEY`を環境変数に設定するよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `uv add typesafe-sdk`で追加し、環境変数`TYPESAFE_API_KEY`を設定する。READMEの例のように`TypeSafeClient`を作り、`system_one`へstateと質問定義を渡して、応答の`choices`から選択結果を読む。

## 変更履歴

- 2026-12-27: 初回登録

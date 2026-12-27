---
name: "GLM-5.3 M5 Ultra inference optimizations and benchmarks"
genre: "model-serving"
url: "https://github.com/LazyLocalLLM/glm53-m5-ultra"
repo: "LazyLocalLLM/glm53-m5-ultra"
license: "Apache-2.0"
stars: 3
language: "HTML"
created: "2026-12-11"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 73396
archived: false
flags: ["unverified"]
risk_notes: "性能値、品質比較、1Mコンテキストの結果はREADME記載の作者測定で、独立実測ではありません。強制最大ファンなど記載された条件に依存し、READMEは一部の高コンテキスト実行でも温度制限が起きたとしています。提供されたREADME本文は末尾が途中で切れているため、手順の全容や依存関係・実行条件の記載は確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131889596518502515"]
fetched_at: "2026-12-27T07:28:30.084976+00:00"
---

# GLM-5.3 M5 Ultra inference optimizations and benchmarks

## 出来ること

- 作者は、mlx-community/GLM-5.3-4bitを512 GB M5 Ultra Mac Studioで動かすための推論最適化と、コンテキスト長別のprefill/decodeベンチマークを掲載しています。READMEでは、スパースインデクサーキーだけを量子化する設定（GLM_AX_K8=idx）とスクラッチ領域の調整を説明し、1MトークンをBF16 latent KV cacheで処理したと報告しています。

## 目的・背景

- READMEによると目的は、単一ストリーム推論の性能を高め、品質低下を抑えることです。速度値は冷間のcodeプロンプト、各条件3種類の固定プロンプト、512トークン出力上限などを用いた作者測定です。温度制限の影響を避けるため強制最大ファンで測定したと説明されています。

## 依存関係

- README本文で確認できる対象モデルはmlx-community/GLM-5.3-4bit（bibprojによるチェックポイント）です。現在のchampionはdrowzeysのGLMポートを基にしたパッチとInferencer LabsのMTP headを使うと記載されています。依存関係の全一覧は提供されたREADME本文から確認できません。

## 実行条件

- 記載された測定環境は80-core GPU搭載の512 GB M5 Ultra Mac Studioです。作者は強制最大ファンを推奨し、難しい場合は実行中のGPU_CLTMとthrottled shareを記録するよう案内しています。1Mコンテキスト測定は1,047,552トークン、BF16 latent KV cacheでの作者報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEで確認できる設定変更の要点は、スパースインデクサーキーのみをGLM_AX_K8=idxで量子化し、iogpu.wired_limit_mb=495000の条件でスクラッチ領域を5.40 GiBに抑えることです。適用・ビルド・起動の完全な手順は、提供されたREADME本文の範囲では確認できません。

## 変更履歴

- 2026-12-27: 初回登録

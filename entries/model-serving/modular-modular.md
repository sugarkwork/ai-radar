---
name: "Modular Platform"
genre: "model-serving"
url: "https://github.com/modular/modular"
repo: "modular/modular"
license: "unknown"
stars: 30223
language: "Mojo"
created: "2023-04-28"
updated: "2026-11-29"
forks: 3264
open_issues: 1210
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1137897
archived: false
flags: ["unverified"]
risk_notes: "MAXの一部ソースとバイナリ配布物にはMAX_LICENSEが適用され、残りのソースとMojoにはApache License 2.0 with LLVM Exceptionsが適用される。第三者ソフトウェアやライブラリのライセンス確認は利用者の責任。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120158286217674939"]
fetched_at: "2026-11-29T23:43:23.677882+00:00"
---

# Modular Platform

## 出来ること

- MAX FrameworkやMojoを使ったAI開発・デプロイ向けのコンポーネントを提供する。READMEにはMAXによるモデルのテキスト生成例があり、MAX inference serverはOpenAI互換エンドポイントとして紹介されている。

## 目的・背景

- Modular Platformのオープンソースコンポーネントを公開するリポジトリ。READMEでは、今後もプラットフォームのソースを順次公開すると説明している。

## 依存関係

- MAXでテキスト生成を試す例は、Qwen/Qwen3.5-0.8Bモデルを指定している。ダウンロードする第三者ソフトウェアやライブラリには、それぞれのライセンス確認が必要。

## 実行条件

- READMEのMAX生成例は互換GPUを必要とし、GPU互換性の案内を参照するよう記載されている。MojoとMAXにはそれぞれのGet startedガイドが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内でMojoを実行する例: `./bazelw run //Mojo:mojo -- Mojo/examples/hello.mojo`。MAXでテキスト生成する例: `./bazelw run //max/python/max/_entrypoints:pipelines -- generate --model Qwen/Qwen3.5-0.8B --max-batch-size 1 --max-length 8000 --prompt "The sky is blue because"`。後者は互換GPUが必要。

## 変更履歴

- 2026-12-04: 初回登録

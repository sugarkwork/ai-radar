---
name: "jev-router"
genre: "model-serving"
url: "https://github.com/prismhq/jev-router"
repo: "prismhq/jev-router"
license: "MIT"
stars: 16
language: "Python"
created: "2026-09-17"
updated: "2026-09-17"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10
archived: false
flags: ["unverified"]
risk_notes: "READMEにはconfig.yamlとrouter.yamlの設定項目の説明がありますが、具体的な設定内容は提示資料に含まれていません。このため、記載されたQuickstartだけで起動できるかは確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135005221445091352"]
fetched_at: "2026-12-21T16:42:18.314604+00:00"
---

# jev-router

## 出来ること

- READMEの説明では、LiteLLMをトランスポートに使い、クライアントが単一のモデルID `jev-router` を指定してリクエストを送ると、候補モデルから処理先を選びます。`TYPESAFE_API_KEY` がある場合はJevが選択し、ない場合は適格候補のうち最も安価なモデルを選ぶベースラインが動作するとされています。画像対応や出力長などの要件で候補を絞り、ツール対応も候補選別の条件に含めるとの説明です。これらはREADMEに記載された機能説明で、実測確認ではありません。

## 目的・背景

- READMEは、OpenAI互換のプロキシを通じて、リクエストに応じたモデル選択を行うオープンソースLLMルーターとして説明しています。READMEによると、Jev利用時はリクエストの直近メッセージの役割と切り詰めたテキスト、画像・ツールのシグナルを含む要約をTypeSafeへ送ります。TypeSafeへコンテキストを共有できない用途ではJevを有効にしないよう注意されています。

## 依存関係

- READMEのQuickstartにあるインストールコマンドは `pip install "litellm[proxy]" pyyaml` です。モデルプロバイダー用のキーを別途用意し、例ではOpenRouterを使用します。Jevによるルーティングには任意でTypeSafeのキーを設定します。

## 実行条件

- README記載の手順では、`OPENROUTER_API_KEY` を設定し、Jevを使う場合は `TYPESAFE_API_KEY` も設定して、`litellm --config config.yaml --port 4000` でプロキシを起動します。`config.yaml` にはLiteLLMのモデル一覧とhook登録、`router.yaml` には候補・能力フラグ・価格・fallback・Jev設定を置く構成と説明されています。候補名は `model_list` の項目と一致させる必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install "litellm[proxy]" pyyaml` を実行します。
2. `OPENROUTER_API_KEY` を設定します。Jevを使う場合は `TYPESAFE_API_KEY` も設定します。キーなしではREADMEの説明上、ローカルの最安候補選択ベースラインが使われます。
3. `config.yaml` と `router.yaml` を用意し、モデル候補やhook、ルーティングポリシーを設定します。
4. `litellm --config config.yaml --port 4000` で起動します。
5. OpenAI互換クライアントからプロキシへ `model: "jev-router"` を指定してリクエストします。READMEのcurl例はURLと認証値が省略・伏字になっているため、完全なコマンド例としては利用できません。

## 変更履歴

- 2026-12-22: 初回登録

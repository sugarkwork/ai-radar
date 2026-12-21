---
name: "awesome-free-ai"
genre: "link-service"
url: "https://github.com/KhairallahA/awesome-free-ai"
repo: "KhairallahA/awesome-free-ai"
license: "MIT"
stars: 508
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
forks: 60
open_issues: 4
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 197
archived: false
flags: ["unverified"]
risk_notes: "142サービス、94のLLM API、110のモデルエンドポイントという数値や各サービスの無料条件はREADMEの記載です。提供元の根拠リンクは示されていますが、この確認ではリンク先や最新の利用条件を照合していません。利用前に提供元の公式情報で確認してください。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Yarad_ai/status/2134598647815811287"]
fetched_at: "2026-12-21T03:43:11.325654+00:00"
---

# awesome-free-ai

## 出来ること

- READMEは、無料AIサービスを7カテゴリに整理し、LLM API、コーディングエージェント、画像・動画・音声、検索、GPU、ローカル実行などの一覧へ案内すると説明しています。各行には無料提供の内容、制限、カード要否、提供元ページへのリンクを載せるとしています。件数や個々のサービスの条件はREADME上の説明です。

## 目的・背景

- AIを無料で利用できるサービスやモデルをまとめ、無料枠の種類（常時無料、定期更新、初回限定）や制限を見分けられるようにすることがREADMEの目的として示されています。READMEは無料枠にも上限や条件があると説明しています。

## 依存関係

- READMEの60秒開始例はPythonの`openai`パッケージを使い、OpenRouterのOpenAI互換APIへ接続する構成です。実際の利用には提供サービスのAPIキーが必要となる例ですが、キー取得条件はこのREADME抜粋だけでは確定できません。

## 実行条件

- READMEの例はPythonからOpenAI互換APIを呼び出す手順です。モデル名に`openrouter/free`を指定し、チャット補完を呼び出す形が掲載されています。利用可能なモデル、無料枠、レート制限はサービス側の条件に依存し、READMEの記載を独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、`openai`の`OpenAI`クライアントを作成し、`base_url`を`https://openrouter.ai/api/v1`、`model`を`openrouter/free`に設定してチャット補完を呼び出します。コード例のAPIキー部分は提示されたREADME本文で伏せ字を含むため、そのまま実行可能な完全なコードとしては掲載しません。

## 変更履歴

- 2026-12-21: 初回登録

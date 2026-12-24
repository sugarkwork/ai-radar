---
name: "Respan Gateway"
genre: "model-serving"
url: "https://github.com/respanai/respan-gateway"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのリポジトリライセンス表記はApache-2.0だが、READMEのバッジはMIT / Apache-2.0と案内している。適用条件は提供されたREADME情報だけでは確定できない。 ライセンス表記に差があります。GitHub APIのリポジトリ情報はApache-2.0ですが、READMEはMITまたはApache-2.0と記載しています。適用条件はLICENSE等で要確認です。機能説明はREADMEに基づき、独立した実機検証は行っていません。"
repo: "respanai/respan-gateway"
stars: 1624
forks: 254
open_issues: 85
size_kb: 16438
language: "Rust"
created: "2026-09-25"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 95
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Av1dlive/status/2123125798358196381"]
fetched_at: "2026-12-24T07:14:54.301728+00:00"
---

# Respan Gateway

## 出来ること

- READMEによると、OpenAI・Anthropic・Geminiのクライアントから各種チャットモデルを呼び出せます。ストリーミング、ツール、画像、推論の変換に加え、音声、動画、音声認識、埋め込み、セグメンテーション等のマルチモーダル機能を掲げています。フォールバック、再試行、遅いプロバイダーとのヘッジ、コスト・遅延・トークンのログも説明されています。これらはREADMEに記載された機能で、実機での確認結果ではありません。

## 目的・背景

- READMEは、既存のSDKを使いながら複数のAI APIへ接続するためのオープンソースAIゲートウェイと説明しています。投稿者は、LiteLLMを動かさずに単一エンドポイント、フォールバック、コストログを使いたい場合や、Anthropic SDKから他モデルを呼びたい場合に試すよう勧めています。

## 依存関係

- READMEにはpip、Cargo、Docker、GitHub Releasesからの導入方法が記載されています。特定の実行時依存関係の一覧は確認できません。

## 実行条件

- READMEの例では `pip install respan-gateway` 後にプロバイダーのAPIキーを環境変数に設定して起動します。プロバイダーキーがない場合はRespanキーでホスト済みモデルへ接続する方法も記載されています。バイナリはmacOS、Linux、Windows向けとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart例：`pip install respan-gateway`、`OPENAI_API_KEY` を設定して `respan-gateway` を起動します。Anthropic Python SDKの例では `base_url` をゲートウェイに向け、`client.messages.create(...)` からモデルを呼び出しています。実際の接続先やキーは環境に合わせて設定してください。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Tokedex"
genre: "model-serving"
url: "https://github.com/ArtificialAnalysis/Tokedex"
repo: "ArtificialAnalysis/Tokedex"
license: "MIT"
stars: 323
language: "TypeScript"
created: "2026-12-02"
updated: "2026-12-22"
forks: 15
open_issues: 2
commits_30d: 38
commit_cadence: "daily"
commits_90d: 38
size_kb: 31689
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、投稿にある v0.1.13 の版情報、内蔵ルーターの3モード、複数ターンでのキャッシュ維持と最大3回の再試行、フォールバック時のレスポンスヘッダー名を確認できない。これらの仕様は未確認。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/OLDPANN/status/2135338179846922719"]
fetched_at: "2026-12-23T01:38:27.310204+00:00"
---

# Tokedex

## 出来ること

- Artificial Analysisのベンチマーク指標を使ったモデル選択、OpenAI Chat Completions・ResponsesとAnthropic Messages APIに対応するゲートウェイ、リクエストの追跡、支出予算・アラート、APIキーのスコープ設定、SSO、ワークスペース管理、再試行とフォールバックをREADMEが説明している。READMEには、これらの機能を使った独立した実測結果は示されていない。

## 目的・背景

- READMEによると、TokedexはArtificial Analysisが公開するモデルルーター兼トークン管理ゲートウェイで、モデルと推論プロバイダーのベンチマークを活用してトークン利用の計測・最適化を支援する。

## 依存関係

- READMEの起動手順はDockerまたはNode.jsを利用する。SDKを使う場合はPython、TypeScript、Rust向けのパッケージが案内されている。

## 実行条件

- ゲートウェイはDockerまたはNode.jsで起動できる。Node.js起動では状態を `~/.tokedex` に保存し、Docker起動では別ボリュームに保存するとREADMEにある。プロバイダーへ直接接続するSDK例では、環境変数 `ANTHROPIC_API_KEY` などのプロバイダーキーを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのエージェント経由の手順: `npm install --global @tokedex/cli` を実行し、コーディングエージェントに `tdx guide` を実行して指示に従うよう依頼する。ゲートウェイを自分で起動する場合は `npx @tokedex/cli gateway run --docker`、または `npx @tokedex/cli gateway run` を実行する。起動成功後、表示されたアドレスを開き、READMEが案内する手順でプライベートなターミナルからマスターキーを確認する。エージェント接続ではダッシュボードの **Home** にある **Connect your coding agent** からエージェントを選び、APIキー行とセットアッププロンプトを作成・コピーする。Codex向け設定では、コピー前にウェブ検索設定を確認するようREADMEが案内している。変換後の検索が公開クエリを送信し、追加料金を発生させる可能性があるとの注意もREADMEにある。投稿者が案内する `tdx guide` のブラウザー承認手順や、承認時にキーが漏れないという説明は投稿者の記述として扱い、ここでは独立確認していない。

## 変更履歴

- 2026-12-23: 初回登録

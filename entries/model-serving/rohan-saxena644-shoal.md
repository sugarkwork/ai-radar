---
name: "Shoal"
genre: "model-serving"
url: "https://github.com/Rohan-Saxena644/Shoal"
repo: "Rohan-Saxena644/Shoal"
license: "unknown"
stars: 0
language: "Go"
created: "2026-11-17"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 13
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "The README describes simulated cache reuse and reports a reference benchmark, but says it does not measure inference latency or model execution. It also says the UDP executable does not expose an LLM serving endpoint. The repository license is unknown in the supplied repository metadata; usage rights are unconfirmed. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/REV1725538/status/2138031209192268174"]
fetched_at: "2026-12-31T20:49:37.711605+00:00"
---

# Shoal

## 出来ること

- SWIM形式のメンバーシップ管理と一貫性ハッシュを使い、各ワーカーが個別に持つプロンプトキャッシュを考慮したLLMリクエストのルーティングを試せます。READMEには、プロンプトの共通部分をキーにするprefix-affinity方式、round-robinとのシミュレーション比較、UDPクラスタでのメンバーシップ確認、間接プローブの手順があります。

## 目的・背景

- 同じ文書を含む異なる質問を同じワーカーへ送ると、ワーカー内のキャッシュを再利用できる可能性があります。一方、人気のある文書を一つのワーカーに集めると、そのワーカーの障害時に影響を受けるリクエストが増えます。Shoalはルーティングとシミュレートしたキャッシュ再利用を調べます。

## 依存関係

- READMEによるとGo標準ライブラリを使用します。

## 実行条件

- READMEで宣言されているGoのバージョンは1.27.4です。例はPOSIXシェルを使い、リポジトリのルートから実行します。推論シミュレーションにはモデル、APIキー、GPU、開放ポートは不要です。UDPクラスタの例では各プロセスに固有のIDとUDPアドレスを割り当て、各ピアを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてルートへ移動し、`go test ./...`でテストを実行します。推論ルーティングの実験は`go test -count=1 -v ./internal/swim -run '^TestInferenceRouting$'`です。3ノードのUDP例は、README記載の`go build -o bin/swim ./cmd/swim`でビルドし、各ノードに異なるID・アドレスと他の2ノードのpeer一覧を指定して起動します。

## 変更履歴

- 2026-12-31: 初回登録

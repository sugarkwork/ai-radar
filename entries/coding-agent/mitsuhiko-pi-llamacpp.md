---
name: "pi-llamacpp"
genre: "coding-agent"
url: "https://github.com/mitsuhiko/pi-llamacpp"
repo: "mitsuhiko/pi-llamacpp"
stars: 145
forks: 13
open_issues: 3
size_kb: 111
language: "TypeScript"
created: "2026-05-09"
updated: "2026-05-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137806041278492698"]
fetched_at: "2027-01-01T08:29:09.354190+00:00"
---

# pi-llamacpp

## 出来ること

- Piに`llamacpp`プロバイダーを登録し、README記載のQwen3.6 GGUFモデルをローカルのllama.cppで実行します。初回利用時に対応するllama.cppランタイムを取得またはビルドし、選択したGGUFモデルを取得して`llama-server`を起動します。Piの終了時にはサーバーを自動停止します。

## 目的・背景

- Piから自己管理型のローカルllama.cpp推論を利用するためのプロバイダー拡張です。READMEは、denseモデルでは全パラメーターが各トークンの処理に参加し、MoEモデルでは一部のエキスパートだけを使う一方、全エキスパートの重みを保存・ロードする必要があると説明しています。性能や実用性の独立した検証結果はREADMEに示されていません。

## 依存関係

- Pi、llama.cpp、およびREADMEに列挙されたQwen3.6 GGUFモデルを使用します。モデルファイルにはllama.cppのMTP/NextN対応が必要で、既定のランタイム経路ではllama.cppのPR #22673の固定スナップショットをビルドします。

## 実行条件

- ランタイム状態は`~/.pi/llamacpp`以下に保存されます。管理サーバーは既定でランダムなlocalhostポートにバインドし、稼働中のエンドポイントを`server.json`に記録します。固定ポートを使う場合は`LLAMACPP_PORT`を設定します。対応OS、必要メモリ、GPU要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install https://github.com/mitsuhiko/pi-llamacpp`でインストールし、Piを再起動するか`/reload`を実行します。Pi内の`/llamacpp`でログ、`/llamacpp status`で状態とパスを確認でき、`/llamacpp stop`で他のリースがない場合に管理サーバーを停止できます。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "Resin"
genre: "model-serving"
url: "https://github.com/Resinat/Resin"
repo: "Resinat/Resin"
license: "MIT"
stars: 2942
language: "Go"
created: "2026-02-28"
updated: "2026-11-26"
forks: 476
open_issues: 38
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 32
size_kb: 9320
archived: false
flags: ["unverified"]
risk_notes: "READMEの「10万超ノード対応」や安定性・性能に関する記述は作者の説明であり、独立した実測結果は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2124475783221858697"]
fetched_at: "2026-12-27T00:57:13.272516+00:00"
---

# Resin

## 出来ること

- プロキシノードを統合し、HTTPフォワードプロキシ、SOCKS5フォワードプロキシ、URLベースのリバースプロキシとして提供する。READMEには、Clash JSON/YAML、sing-box JSON、URI行形式、プレーンHTTPプロキシ行、Base64で包んだテキスト形式の購読を扱えるとある。Web UIで購読を追加し、ノードの状態やログを確認する機能も説明されている。

## 目的・背景

- READMEでは、不安定なプロキシノードをまとめて単一の入口から利用し、セッション固定やヘルスチェック、ノード切り替えを行う用途を掲げている。これらの性能・安定性に関する効果はREADME作者の説明で、独立実測は確認していない。

## 依存関係

- READMEのクイックスタートではDocker Composeを推奨している。Dockerを使わない場合の配備方法にも案内があるが、提示されたREADME本文の範囲では詳細を確認できない。

## 実行条件

- READMEのDocker Compose例では、`ghcr.io/resinat/resin:latest`を使い、`RESIN_ADMIN_TOKEN`、`RESIN_PROXY_TOKEN`、`RESIN_LISTEN_ADDRESS`、`RESIN_PORT`を設定して`docker compose up -d`で起動する。管理画面の既定ポート例は2260。追加のエンドポイントポートを使う場合は、コンテナ起動時にポート公開が必要と説明されている。

対応言語: READMEの表示言語としてEnglishと简体中文を確認。これはREADMEの言語であり、ソフトウェアの入出力機能の対応言語を示すものではない。（出典: https://github.com/Resinat/Resin）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、(1) Docker ComposeでResinを起動する、(2) ブラウザーから管理画面に入り、設定した`RESIN_ADMIN_TOKEN`でログインしてSubscriptionsから購読を追加する、(3) クライアントにHTTPフォワード、SOCKS5フォワード、またはリバースプロキシの接続方法を設定する、の3段階。

## 変更履歴

- 2026-12-27: 初回登録

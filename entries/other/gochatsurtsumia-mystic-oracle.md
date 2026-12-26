---
name: "Mystic Oracle"
genre: "other"
url: "https://github.com/Gochatsurtsumia/mystic-oracle"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象URLはGochatsurtsumia/mystic-oracleだが、READMEのclone手順はGochatsurtsumia/experimentを指定している。対象リポジトリで手順が成立するかはREADMEから確認できない。 READMEのセットアップ手順は別リポジトリ「Gochatsurtsumia/experiment」をcloneするよう案内しており、対象リポジトリとの食い違いがあります。対象リポジトリで手順を再現できるか、記載された機能が動作するかは未確認です。 GitHub APIでライセンスを確認できていません。"
repo: "Gochatsurtsumia/mystic-oracle"
stars: 45
forks: 6
open_issues: 0
size_kb: 1235
language: "CSS"
created: "2025-10-22"
updated: "2025-10-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132914589386031405"]
fetched_at: "2026-12-26T09:14:13.107872+00:00"
---

# Mystic Oracle

## 出来ること

- READMEは、GroqのLlama 3モデルを使って質問に占い風の応答を返すWebアプリとして紹介しています。また、光るアニメーションUI、レスポンシブ対応、APIキーをフロントエンドに露出させないバックエンドプロキシを機能として挙げています。これらはREADME上の説明で、動作を独立確認したものではありません。

## 目的・背景

- READMEでは、運勢や未来について尋ねる対話型AI占いWebアプリとして説明されています。

## 依存関係

- README記載の構成は、フロントエンドがReactとVite、バックエンドがNode.jsとExpressです。バックエンド用のGroq APIキーと、フロントエンド用のバックエンドAPI URLを環境変数に設定する手順があります。

## 実行条件

- READMEの手順では、backendとfrontendそれぞれでnpm installを実行し、backendでnpm start、frontendでnpm run devを実行します。APIキーなどの環境変数設定も記載されています。ただし、clone先として案内されるリポジトリ名が対象と一致しないため、対象リポジトリでの実行条件は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順序は、リポジトリをcloneし、backendで依存関係をインストールして.envにGroq APIキーを設定しnpm start、続いてfrontendで依存関係をインストールして.envにバックエンドAPI URLを設定しnpm run dev、です。READMEのclone先は対象リポジトリと異なるため、この手順を対象リポジトリで再現できるかは未確認です。

## 変更履歴

- 2026-12-26: 初回登録

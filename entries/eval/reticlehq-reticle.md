---
name: "Reticle"
genre: "eval"
url: "https://github.com/reticlehq/reticle"
repo: "reticlehq/reticle"
license: "Apache-2.0"
stars: 1376
language: "TypeScript"
created: "2026-06-11"
updated: "2026-12-27"
forks: 316
open_issues: 217
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 169618
archived: false
flags: ["unverified"]
risk_notes: "READMEの主張に基づく紹介であり、記載された効果や動作は独立に検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131166998994502059"]
fetched_at: "2026-12-27T22:47:46.088948+00:00"
---

# Reticle

## 出来ること

- READMEでは、ReticleはMCP対応エージェントが変更したアプリをブラウザーまたはデスクトップ上で操作し、結果を pass / fail / cannot tell と証拠付きで返すツールと説明されている。ブラウザー検証ではリクエストと応答、アプリ状態、コンソール、要素のソース行を扱い、デスクトップ検証ではアクセシビリティツリーを使うとしている。

## 目的・背景

- エージェントが「完了」と報告した変更について、アプリ上で実際に起きたことを確認し、証拠を添えて判定することを目的としている、とREADMEは説明している。

## 依存関係

- READMEのQuick startではNode.js 20.11以上が必要とされる。プロジェクトへのSDK導入とエージェント接続には、対象アプリおよび利用するコーディングエージェントが必要。

## 実行条件

- READMEによると、初回の簡易チェックはローカルで実行するWebアプリを対象に、`npx @reticlehq/server` で実行する。エージェント連携は同じプロジェクトフォルダーで `npx @reticlehq/server init` を実行する。READMEはブラウザー機能とmacOS・Windows・Linuxのデスクトップ機能を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20.11以上を用意し、ローカルWebアプリのフォルダーで `npx @reticlehq/server` を実行して簡易チェックする。
2. 出力された次の手順に従い、同じフォルダーで `npx @reticlehq/server init` を実行してSDKとエージェント連携を設定する。
3. `npx @reticlehq/server status` で接続状態を確認する。READMEには `init --dry-run` で変更予定を表示する方法も記載されている。

## 変更履歴

- 2026-12-27: 初回登録

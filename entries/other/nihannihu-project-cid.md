---
name: "Project CID — Case 01: Carriage No. 4 (The Monsoon Express)"
genre: "other"
url: "https://github.com/nihannihu/project-cid"
repo: "nihannihu/project-cid"
license: "unknown"
stars: 7
language: "TypeScript"
created: "2026-12-08"
updated: "2026-12-26"
forks: 5
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 9865
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能・構成・実行手順を説明する一次資料として確認した。ゲームの実際の動作や記載された機能の有効性は独立検証していない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131765769214230661"]
fetched_at: "2026-12-27T08:32:55.000054+00:00"
---

# Project CID — Case 01: Carriage No. 4 (The Monsoon Express)

## 出来ること

- READMEでは、3Dの調査机で事件ファイル、日誌、証拠コルクボード、端末、暗号化電話を操作し、9枚の証拠写真を調べるゲームと説明されている。2〜4人の協力プレイでは、手掛かり、ボード上のカードや線、容疑者の状態などを共有するとうたっている。証拠を使った尋問や、サーバー上の事件の真相データに照合する起訴状作成・模擬裁判も記載されている。これらはREADMEの説明であり、独立した動作確認結果ではない。

## 目的・背景

- READMEは、事件捜査と協力型ミステリーを組み合わせた3Dノワールゲームとして紹介している。

## 依存関係

- README記載の構成は、React 19、Vite、Three.js / React Three Fiber、Node 22、WebSocket、Cloudflare Workers、Durable Objects、D1。Forensics WASMパッケージはRustの`wasm32-unknown-unknown`向けとされる。

## 実行条件

- READMEのローカル開発手順は、Node 22のリアルタイムサーバーとViteクライアントを別々に起動する構成。サーバー側で`npm --prefix apps/realtime-server install`と`npm run dev:server`、クライアント側で`npm --prefix apps/client install`と`npm run dev:client`を実行し、ブラウザーで開く。READMEにはCloudflareローカル構成とDockerの手順もある。記載内容の実行・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、別々のターミナルで`npm --prefix apps/realtime-server install`、`npm run dev:server`と、`npm --prefix apps/client install`、`npm run dev:client`を実行する。ブラウザーからViteの開発サーバーへアクセスする。

## 変更履歴

- 2026-12-27: 初回登録

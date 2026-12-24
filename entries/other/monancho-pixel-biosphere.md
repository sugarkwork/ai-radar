---
name: "Pixel Biosphere"
genre: "other"
url: "https://github.com/monancho/pixel-biosphere"
repo: "monancho/pixel-biosphere"
license: "unknown"
language: "TypeScript"
created: "2026-11-29"
updated: "2026-11-29"
forks: 5
open_issues: 0
commit_cadence: "weekly"
size_kb: 19151
archived: false
flags: ["unverified"]
risk_notes: "READMEではコードはMITとされる一方、画像・スプライト等のアート素材はAll rights reservedで、再利用には許可が必要とされている。コードのライセンスをアート素材に適用しないこと。 GitHub APIでライセンスを確認できていません。"
stars: 6
commits_30d: 9
commits_90d: 9
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133774259147452850"]
fetched_at: "2026-12-24T12:18:42.389331+00:00"
---

# Pixel Biosphere

## 出来ること

- READMEによると、単一seedから地形、河川、気候帯、植生を決定論的に生成し、WebGPUで惑星を球体・地図・地上視点へ切り替えて探索できる。天候、昼夜、雲、環境音も説明されている。これはREADMEの機能説明であり、独立した動作検証結果ではない。

## 目的・背景

- 地図で終わるワールド生成器を越えて、惑星全体を歩いて探索できるプロシージャルなピクセルアート世界を作るproof of conceptとして説明されている。

## 依存関係

- README記載の構成はTypeScript、Web Workers、WebGPU。ローカル起動にはNode.js 24以上とnpmを使う。

## 実行条件

- READMEでは、ホスト版デモはWebGPU対応の最近のChromeまたはEdge（デスクトップ）を案内している。FAQではWindowsデスクトップの最近のChromeとEdgeでテストしたと記載。WebGPU非対応ブラウザーでは案内とプレビューが表示されるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルではリポジトリを取得後、Node.js 24以上の環境で `npm install`、続けて `npm run dev` を実行し、表示されたアドレスに `/explore.html` を付けて開く。新しいseedは初回に地域マップをバックグラウンド生成するとの説明がある。

## 変更履歴

- 2026-12-24: 初回登録

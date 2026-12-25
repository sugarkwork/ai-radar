---
name: "Baku Circuit"
genre: "other"
url: "https://github.com/huseynovvusal/baku-circuit"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは不明。READMEにゲーム本体の利用・再配布条件やNode.jsの対応バージョンの記載はない。 GitHub APIでライセンスを確認できていません。"
repo: "huseynovvusal/baku-circuit"
stars: 12
forks: 0
open_issues: 0
size_kb: 214978
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133434515687428503"]
fetched_at: "2026-12-25T06:44:54.593225+00:00"
---

# Baku Circuit

## 出来ること

- READMEによると、バクー市街地コースを再現したボクセル調のレースゲーム。20台のレース、練習・予選・スプリント・決勝、6ラウンドの選手権、タイヤ戦略、セーフティカー、赤旗、リプレイに対応する。キーボードとゲームパッドで操作できる。

## 目的・背景

- OpenStreetMapとSRTMを利用して5.96 kmのコースを構築。READMEは120 Hzの決定論的シミュレーションと入力に基づく設計を説明している。マルチプレイヤーは将来を見据えた設計として記載されている。

## 依存関係

- Vite、TypeScript（strict）、Canvas 2D、Vitestを使用。

## 実行条件

- ブラウザで実行する構成。ローカル起動にはnpmコマンドを使用する。READMEにNode.jsやブラウザの最低バージョンの指定はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで `npm install`、続いて `npm run dev` を実行し、表示されたURLをブラウザで開く。開発時の検査は `npm run typecheck && npm run lint && npm test && npm run build`。

## 変更履歴

- 2026-12-25: 初回登録

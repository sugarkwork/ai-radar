---
name: "Idle Fishing"
genre: "other"
url: "https://github.com/goateddhleminh/Idle-Fishing"
repo: "goateddhleminh/Idle-Fishing"
license: "unknown"
stars: 13
language: "TypeScript"
created: "2026-11-17"
updated: "2026-12-03"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 202
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: README冒頭は「zero-dependency」と主張するが、同じREADMEの技術スタックにReact、TypeScript、Vite、Tailwind CSSを挙げ、導入手順にnpm installを記載している。 READMEは「zero-dependency」と説明する一方、React、TypeScript、Vite、Tailwind CSSを技術スタックに挙げ、Node.js/npmによる導入手順も記載している。依存関係なしという表現と具体的な構成が食い違うため、依存関係はREADME記載の技術スタックと手順に基づいて記載。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132755037369913442"]
fetched_at: "2026-12-26T10:23:55.990762+00:00"
---

# Idle Fishing

## 出来ること

- READMEでは、手動のタイミング操作によるリールと、コインでアップグレードする自動リールを備えた釣りゲームと説明されている。魚65種、5つのバイオーム、30種の遺物、魚の変異、捕獲済み・未捕獲を示す図鑑を記載。

## 目的・背景

- READMEの説明では、レトロなピクセルアートの放置・インクリメンタル釣りゲーム。ゲーム状態の保存やオフライン進行にも対応するとしている。

## 依存関係

- READMEの技術スタックはReact 18.3、TypeScript 5.6、Vite 6.0、Tailwind CSS v4を記載。音声はWeb Audio APIで合成すると説明。README内の「zero-dependency」という表現とは記載内容が食い違う。

## 実行条件

- README記載の前提条件はNode.js v18.0以上、npm v9.0以上（またはpnpm/yarn）。手順はリポジトリをcloneし、npm install、npm run devを実行してブラウザーで開く。実行確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/goateddhleminh/Idle-Fishing.git`、`cd Idle-Fishing`、`npm install`、`npm run dev`。

## 変更履歴

- 2026-12-26: 初回登録

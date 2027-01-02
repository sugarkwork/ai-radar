---
name: "Ecctrl"
genre: "3d-motion"
url: "https://github.com/pmndrs/ecctrl"
repo: "pmndrs/ecctrl"
license: "MIT"
stars: 835
language: "TypeScript"
created: "2023-09-17"
updated: "2026-09-06"
forks: 111
open_issues: 53
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33953
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2139037046979092953"]
fetched_at: "2027-01-02T14:40:44.626652+00:00"
---

# Ecctrl

## 出来ること

- 公式READMEは、React Three FiberとRapier向けの物理ベースのキャラクター、車両、ドローン、カスタム重力コントローラーを紹介しています。カスタム重力、ShapeCast方式のキャラクター制御、タッチ入力、アニメーション状態、時間制御、カーブ編集なども機能として挙げています。これらはREADMEに記載された作者の説明で、独立した実機検証はしていません。

## 目的・背景

- ゲームやシミュレーションで、操作対象を物理世界の一部として動かすためのコントローラーツールキットとして説明されています。

## 依存関係

- README記載のpeer dependenciesはthree、react、react-dom、@react-three/fiber、@react-three/rapierです。Dreiはキーボード操作やカメラ補助などに使う任意依存、levaはカーブエディターやデバッグパネル用の任意依存です。

## 実行条件

- READMEのバッジにはthree.js 0.184+、React Three Fiber 9.4+、react-three-rapier 2.2+とあります。実行環境のOS条件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`npm install ecctrl` とpeer dependenciesの導入後、`<Physics>` 内に `<KeyboardControls>` と `<Ecctrl>` を配置し、キャラクターモデルを子要素にする構成です。カスタム重力を使う場合はRapierの重力を `[0, 0, 0]` に設定し、`<Ecctrl enableCustomGravity>` を使う例が掲載されています。

## 変更履歴

- 2027-01-02: 初回登録

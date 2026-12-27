---
name: "bot-avatar"
genre: "3d-motion"
url: "https://github.com/Jaciezyt/bot-avatar"
repo: "Jaciezyt/bot-avatar"
license: "MIT"
stars: 509
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-25"
forks: 29
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9254
archived: false
flags: ["unverified"]
risk_notes: "READMEではコードはMITライセンスですが、同梱デモキャラクター素材（Rin、Nadeshiko等）は非商用デモ用途とされています。コードのライセンスと素材の利用条件を区別してください。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131320586458870073"]
fetched_at: "2026-12-27T18:32:00.518865+00:00"
---

# bot-avatar

## 出来ること

- 正面向きのイラストから、視線が先行して頭部がカーソル方向を向くような疑似3Dアバターを表示するWebコンポーネント。表情の保持、nodなどのアクション、独自のキーフレームクリップに対応するとREADMEに記載されています。

## 目的・背景

- Grok / Xのチャット一覧にある、頭を向けるボットアバターを再現するプロジェクトとして説明されています。

## 依存関係

- READMEの導入例ではpnpmでVue 3向けの@bot-avatar/vue、React 18 / 19向けの@bot-avatar/react、またはWeb Component向けの@bot-avatar/coreを追加します。

## 実行条件

- ブラウザー上で動作するWebGLコンポーネントとして説明されています。SSRにも対応するとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、利用する環境に合わせてパッケージを追加し、アバターパックを読み込んでコンポーネントへ渡します。独自アバターはオンラインMakerで提示された2つのプロンプトを画像モデルに渡し、生成画像をMakerに投入してBuild avatarを実行、調整後にJSONパックとして保存します。

## 変更履歴

- 2026-12-27: 初回登録

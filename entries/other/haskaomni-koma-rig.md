---
name: "KomaRig"
genre: "other"
url: "https://github.com/haskaomni/koma-rig"
repo: "haskaomni/koma-rig"
license: "MIT"
stars: 402
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-24"
forks: 58
open_issues: 0
commits_30d: 42
commit_cadence: "daily"
commits_90d: 42
size_kb: 90501
archived: false
flags: ["unverified"]
risk_notes: "AIによる生成・分解には設定したAPIプロバイダーの利用条件が関わるが、料金や各プロバイダーの利用条件はREADMEでは確認できない。機能とデモの記述は作者による説明で、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131078999229219165"]
fetched_at: "2026-12-27T23:50:28.286053+00:00"
---

# KomaRig

## 出来ること

- READMEでは、静止画のキャラクターイラストをレイヤーに分け、ブラウザー上で2.5Dのメッシュ変形と物理駆動を設定するWebワークベンチと説明されています。作者の記載では、画像のアップロードまたはプロンプトからの生成、AIによる複数モードの分解、ローカルのAPIキー不要な輪郭ベースの簡易分解、頭部追従・表情差分・髪の揺れなどを扱います。個別キャラクターのZIP書き出しと再読み込みにも対応するとREADMEにあります。これらはREADME上の機能説明で、独立した実動作確認はありません。

## 目的・背景

- 二次元立ち絵やバーチャルキャラクター向けに、1枚のイラストからレイヤー素材を作り、リアルタイムのリグ・物理表現を設定するためのオープンソースWeb作業環境として紹介されています。

## 依存関係

- README記載の技術構成はReact 19、TypeScript、Vite 8、Tailwind CSS 4、Canvas 2D、Express 5、Server-Sent Events、`@google/genai`です。AI機能の接続先としてGoogle Gemini APIまたはOpenAI互換中継を設定できると記載されています。

## 実行条件

- ローカル実行の環境要件はNode.js 20以上、npm 10以上です。READMEの手順はリポジトリを取得して`npm install`、`npm run dev`を実行する流れです。AI機能にはAPI設定が必要ですが、APIキー不要の内蔵サンプルとローカル簡易分解もREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカル起動手順：`git clone https://github.com/haskaomni/koma-rig.git`、`cd koma-rig`、`npm install`、`npm run dev`。AIによる分解・生成を使う場合は、画面のAPI設定または`.env`で利用するプロバイダーとキーを設定します。

## 変更履歴

- 2026-12-28: 初回登録

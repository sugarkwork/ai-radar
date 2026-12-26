---
name: "NPC Workshop"
genre: "agent-framework"
url: "https://github.com/petar227p/npc-workshop"
repo: "petar227p/npc-workshop"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-10-27"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 19720
archived: false
flags: ["unverified"]
risk_notes: "モデル利用時の挙動やデモの実用性は独立検証していません。README記載の機能・評価結果は作者による説明です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136733767557419055"]
fetched_at: "2026-12-26T21:03:09.933557+00:00"
---

# NPC Workshop

## 出来ること

- READMEによると、NPCの人格・能力・権限・カタログ・スケジュールなどを編集し、独立セッションでテストできます。NPCは`.npc.json`として出力でき、HTTP APIを通じてゲームから利用する構成です。モデルは会話と行動案を生成し、コード側のledgerが提案を検証して、妥当な行動のみをイベントとして確定します。

## 目的・背景

- ゲーム内の会話生成と、価格・在庫・所持金・納期などの権威ある状態変更を分離する設計です。READMEでは、モデルが状態を書き換えず、ルール検証とイベントログを通してゲーム状態を管理すると説明しています。

## 依存関係

- README記載の主な構成はTypeScript、Zodによる提案の検証、Meta Museモデル群です。ライブ会話などのモデル機能にはMeta Model APIキーまたはBaseten APIキーが必要になる場合があります。モデル呼び出しなしで利用できるエディターや検証機能もあるとREADMEに記載されています。

## 実行条件

- Node.js 24以降が必要とREADMEに記載されています。READMEのQuick startは`npm install`、`.env.example`から`.env`を作成、`npm run dev`の順です。APIサーバーの既定ポートは8787です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、依存関係をインストールし、`.env.example`を`.env`へコピーして`npm run dev`を実行することです。Workshopでテンプレート等からNPCの下書きを作成し、設定・テスト後に`.npc.json`としてダウンロードできます。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Gentle Emote"
genre: "coding-agent"
url: "https://github.com/efolchmontiel/gentle-emote"
repo: "efolchmontiel/gentle-emote"
license: "MIT"
stars: 27
language: "TypeScript"
created: "2026-10-26"
updated: "2026-11-05"
forks: 3
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 24
size_kb: 10645
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122223179514961943"]
fetched_at: "2026-12-21T17:10:01.783028+00:00"
---

# Gentle Emote

## 出来ること

- 公式READMEによると、Gentle EmoteはPiとGentle Shellで使える端末拡張で、プロンプト左側の枠内にピクセルアートのアバターを表示し、エージェントの状態に応じた場面を演出します。READMEは、ローカルセッションイベントのみを監視し、モデル呼び出し・コンテキスト使用・ネットワーク通信は行わないと説明しています。状態表示の一部（subagent、jobs、yolo、super-yolo、remember）は対応するGentle ShellツールまたはEngram拡張が必要で、それらがない場合は通常のPiでは発火しないと記載されています。

## 目的・背景

- READMEでは、Gentlemanのピクセルアートを端末のプロンプト横に表示し、エージェントが何をしているかを状態別に演出する拡張として紹介されています。モデル利用やコンテキスト消費を伴わないという説明は作者によるREADME上の記述です。

## 依存関係

- READMEによると、PiまたはGentle Shellで使用します。subagent、jobs、yolo、super-yolo、rememberの各状態を表示するには、対応するGentle ShellツールまたはEngram拡張が必要です。その他の状態は通常のPiでも動作するとREADMEに記載されています。

## 実行条件

- README記載の導入方法は、Gentle Shellでは `gentle-shell install npm:gentle-emote`、Piでは `pi install npm:gentle-emote` です。導入後にセッションを再起動するか `/reload` を実行します。設定はグローバルの `<agent dir>/extensions/gentle-emote/config.json` またはプロジェクト内の `.pi/extensions/gentle-emote/config.json` に置けるとREADMEにあります。動作確認は実施していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piのセッションで `pi install npm:gentle-emote` を実行し、セッションを再起動するか `/reload` を実行します。READMEによれば `/emote` で状態一覧、`/emote <state>` で状態のプレビュー、`/emote demo` で全状態の連続再生ができます。

## 変更履歴

- 2026-12-22: 初回登録

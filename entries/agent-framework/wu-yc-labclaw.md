---
name: "LabClaw"
genre: "agent-framework"
url: "https://github.com/wu-yc/LabClaw"
repo: "wu-yc/LabClaw"
license: "unknown"
stars: 1096
language: "unknown"
created: "2026-03-06"
updated: "2026-03-19"
forks: 167
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14424
archived: false
flags: ["unverified"]
risk_notes: "READMEの概要では240スキルと記載される一方、カタログ見出しには「Biology & Life Sciences — 66 skills」とあり、冒頭の領域別集計86件と一致しない。個別スキルの動作やREADME記載の利用実績は独立確認していない。LICENSEバッジはMITを示すが、添付READMEだけではライセンス本文や利用条件を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Rucyinthefire/status/2124993380245819436"]
fetched_at: "2026-12-27T18:24:11.146248+00:00"
---

# LabClaw

## 出来ること

- 生物医学研究向けの`SKILL.md`集を、OpenClaw互換エージェントで使うためのライブラリ。READMEは、各スキルがツールを使う場面、呼び出し方、出力の種類を説明するとしている。対象領域として生物学、ラボ自動化、Vision/XR、創薬、医療、データサイエンス、文献調査、科学可視化を挙げる。

## 目的・背景

- 汎用プロンプト集ではなく、研究ワークフローに合わせて全体または必要なスキルのフォルダを選んで使える、モジュール型のスキル層として紹介されている。

## 依存関係

- READMEはOpenClaw互換エージェントを対象としている。個別スキルが呼び出すツールや依存関係はスキルごとに異なるため、このREADMEだけでは特定できない。

## 実行条件

- READMEのクイックスタートはOpenClawに`install https://github.com/wu-yc/LabClaw`と送る方法を示す。全スキルまたは必要なスキルフォルダだけを使えるとしている。環境要件や個別ツールの導入条件はこのREADMEには記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OpenClawに次のメッセージを送る。
```bash
install https://github.com/wu-yc/LabClaw
```
READMEはこれを「3-Second Quick Start」として掲載している。

## 変更履歴

- 2026-12-27: 初回登録

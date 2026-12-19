---
name: "堪舆子 · 传统风水与八字顾问"
genre: "coding-agent"
url: "https://github.com/voidforall/fengshui.skill"
repo: "voidforall/fengshui.skill"
license: "MIT"
stars: 680
language: "Python"
created: "2026-04-11"
updated: "2026-11-24"
forks: 108
open_issues: 1
commits_30d: 28
commit_cadence: "daily"
commits_90d: 76
size_kb: 25635
archived: false
flags: ["unverified"]
risk_notes: "日本語での入出力対応はREADMEで確認できない。記載された機能・出力例の実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/ruyi3699/status/2122033641224093835"]
fetched_at: "2026-12-19T17:14:13.037712+00:00"
---

# 堪舆子 · 传统风水与八字顾问

## 出来ること

- READMEでは、玄空飛星・八宅による住宅相談、择日、八字の解釈、城市五行地图、典籍の引用付き問答を機能として説明している。盤面・地図の英語版も生成すると記載。これらはプロジェクト作者の説明であり、効果を独立検証したものではない。

## 目的・背景

- READMEは、排盤・暦法・查表を決定的なスクリプトで計算し、モデルに解釈を担当させる設計と説明している。また、ルールや引用に出典と確認状態を付けるとしている。

## 依存関係

- READMEには、導入に npx skills add を使う手順がある。個別の依存パッケージやバージョン要件はREADME本文から確認できない。

## 実行条件

- READMEによると、Agent Skills対応エージェントで利用でき、Claude Code、Codex CLIなど30以上に対応すると説明されている。自然言語で質問する利用方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンド例：
```bash
npx skills add voidforall/fengshui.skill --skill fengshui-master
npx skills add voidforall/fengshui.skill --skill bazi-mingli
npx skills add voidforall/fengshui.skill --skill city-wuxing-map
```
導入後は自然言語で質問する。skill名を省略すると3種類から選択でき、`--skill '*'` で全て導入できるとREADMEにある。

## 変更履歴

- 2026-12-19: 初回登録

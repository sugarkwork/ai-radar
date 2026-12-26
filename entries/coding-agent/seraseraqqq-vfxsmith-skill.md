---
name: "vfxsmith-skill"
genre: "coding-agent"
url: "https://github.com/seraseraqqq/vfxsmith-skill"
repo: "seraseraqqq/vfxsmith-skill"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-11"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 11200
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2136658005055639985"]
fetched_at: "2026-12-26T04:26:46.434387+00:00"
---

# vfxsmith-skill

## 出来ること

- READMEによると、Claude Code、Codex、Antigravity、Cursor向けの3種類のコーディングエージェントスキルを同梱。Node 18以上・依存なしのピクセルVFX作成と3DからピクセルへのIKスケルトン動作連携、Python 3.10以上を使う2.5Dシーンおよび2D横スクロール背景の制作を扱う。VFXはパーツ単位の編集、複数エフェクトの構成、軌道からのリグ動作生成、透明PNGスプライトシート等の書き出し手順を掲載。シーン系スキルは静止PNGと個別の透過GIFに動く要素を分ける設計を説明する。これらの機能・品質の記述はREADMEの説明であり、独立検証ではない。

## 目的・背景

- READMEは、スクリプトやコーディングエージェントで作るピクセルVFXにおけるディザ状のフェード、再利用しにくい一体型ファイル、キャラクター動作と同期しないエフェクトの課題を挙げ、パーツ編集・部品再利用・軌道に沿ったスケルトン連携を目的として説明している。

## 依存関係

- README記載: VFXのランタイムはNode 18以上で依存なし。シーン系スキルはPython 3.10以上、pillow、numpy、および依存なしのブラウザ用JavaScriptエンジンを使用。

## 実行条件

- READMEのQuickstartでは、リポジトリをcloneし、`npm run preview`でブラウザプレビュー、`npm run check`で品質チェック、`npm run render`で書き出す手順を掲載。個別スキルの配置先としてプロジェクトの`.agents/skills/`または`.claude/skills/`を案内。シーン系の導入にはrequirements.txtからのPython依存インストールを記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VFXの例は、スキルフォルダをプロジェクトの`.agents/skills/`または`.claude/skills/`へコピーし、`node tools/new.mjs my-effects/frost-nova`で雛形を作成、`node tools/check.mjs my-effects/frost-nova.js`でチェック、`node tools/render.mjs my-effects/frost-nova.js --act --sheet --separate --contact --rig-json`でレンダリングと書き出しを行う。READMEに掲載された手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録

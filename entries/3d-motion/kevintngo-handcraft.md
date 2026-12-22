---
name: "Handcraft"
genre: "3d-motion"
url: "https://github.com/kevintngo/handcraft"
repo: "kevintngo/handcraft"
stars: 252
forks: 29
open_issues: 0
size_kb: 132468
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134530846598262959"]
fetched_at: "2026-12-21T08:09:37.696936+00:00"
---

# Handcraft

## 出来ること

- 左右それぞれに適用できる64種類の手のモーションを60 fpsで収録。ブラウザデモで操作を確認し、Full interactionから参照用の両手を含むGLBを書き出せる。指のトラックと任意の手首レイヤーを既存キャラクターに利用できるとREADMEは説明している。

## 目的・背景

- ロープを引く、スタイラスで描く、ボールを渡すなどの接触動作を制作するための素材。重量や小道具への反応は編集可能なトラックに焼き込まれており、作者はライブ物理を追加する前にキャラクターと小道具の寸法に合わせるよう案内している。

## 依存関係

- READMEはBlender 5.2、Unreal Engine 5.9、glTFの利用先を案内している。Unreal向けには付属プラグインを使用する。追加依存関係の詳細は添付READMEに記載されていない。

## 実行条件

- README記載の対象はBlender 5.2とUnreal Engine 5.9。ブラウザでのリグ調整はローカル実行と説明されている。ライセンスはMIT。対応OSやブラウザの具体的なバージョンは添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザデモを開き、対象動作を選択する。GLBが必要なら Export clip → Full interaction を選ぶ。Blenderでは Interactions.blend を開いて再生し、Action Editorで HC_AdvanceLine_r を選択する。Unrealでは Handcraft プラグインをプロジェクトにコピーし、Interactions → Grips → HC_Line_r をプレビューする。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "turntable-person"
genre: "3d-motion"
url: "https://github.com/kesusugar/turntable-person"
repo: "kesusugar/turntable-person"
license: "MIT"
stars: 41
language: "Python"
created: "2026-12-28"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 214
archived: false
flags: ["unverified"]
risk_notes: "手順の再現性と新しい人物での成果は独立検証されていない。READMEは実プロジェクトで受け入れられた人物を作成したと述べるが、別プロジェクトでの確認ではない。GNMの重みはリポジトリに含まれず、別途取得が必要。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/CY160909/status/2138167242881720622"]
fetched_at: "2026-12-30T16:30:51.309495+00:00"
---

# turntable-person

## 出来ること

- 体と顔のターンテーブル動画を入力として、人物の近景GLB（骨格、6種類の動作、14種類の表情、まばたき付き）と、最大8,700三角形の遠景用GLBを作る12段階のエージェント向け手順書・ツール群。README記載の目標仕様は近景48,000〜55,000三角形、ファイル最大5.6 MB。

## 目的・背景

- 人物制作を形状、肌、髪などの段階に分け、各段階の合否確認や担当分けを行う制作手順を提供する。READMEは、顔写真の特徴を描き直さずメッシュを写真の輪郭に合わせること、スタジオレンダーだけで判断せずゲーム内の小サイズ・影・夜間環境でも確認することを推奨している。

## 依存関係

- Blender、Pythonツール、Google GNMが必要。GNMの重みは別途取得する。ゲームエンジンは基本工程に不要で、Godot 4.5.1は任意の連携例にのみ登場する。

## 実行条件

- 成人の人物を対象とし、全身と顔それぞれ約12秒・縦3:4・360度回転の動画を用意する。全身動画は静止した姿勢、顔動画は頭を正面に保ち視線を固定、口を動かさない仕様。身長はメートル単位で指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、SETUP.mdでPythonツール、Blender、Google GNMを準備し、START.mdの依頼文に人物名・身長と2本の動画を添付してエージェントに渡し、SKILL.mdの12段階に沿って進める。

## 変更履歴

- 2026-12-30: 初回登録

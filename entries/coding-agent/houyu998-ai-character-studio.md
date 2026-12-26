---
name: "AI Character Studio"
genre: "coding-agent"
url: "https://github.com/houyu998/ai-character-studio"
repo: "houyu998/ai-character-studio"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEによると、このリポジトリから実行できるのはStage A（人体ドラフト）で、Stage C〜Hは作例に基づく手順のみ。該当段階の専用ビルダースクリプトは含まれない。READMEに記載されたテストは作者の報告で、独立した動作確認ではない。"
stars: 0
forks: 0
open_issues: 5
size_kb: 1733
language: "Python"
created: "2026-10-21"
updated: "2026-10-21"
archived: false
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136816802860507436"]
fetched_at: "2026-12-26T21:01:29.866387+00:00"
---

# AI Character Studio

## 出来ること

- Blender上でAIコーディングエージェントに既存アドオンを操作させ、人体モデルの作成・編集やリグを含むキャラクター制作を支援する構成。AIがメッシュを一から生成するのではなく、Blender PythonでMPFB、Rigifyなどを操作するとREADMEにある。色付きポイントと赤線で編集位置・範囲・方向を指定し、変更ごとに新しい版を保存、同じカメラからの変更前後画像を出力する設計。

## 目的・背景

- 「少し大きく」といった曖昧な編集指示を、位置・範囲・方向・量を示すポイントや線に置き換え、人の審美判断とエージェントによる操作をつなぐことを目指す。

## 依存関係

- MPFB 2は別途インストールが必要。RigifyはBlenderに同梱。FaceBuilder、ヘア編集アドオン、Mixamoモーションは任意で、必要なものは利用者が別途用意する。各アドオンには独自ライセンスが適用される。

## 実行条件

- README記載の要件はBlender 4.4（他の版は未テスト）とMPFB 2。クイックスタートはWindows上のBlender 4.4とMPFB 2でテストしたと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MPFBをインストールして有効化し、空のシーンから次を実行する。

`blender -b --factory-startup --python quickstart/first_body.py -- --size M --out my_character`

`--size`はXS、S、M、L、XL、2XLなど。出力先には`.blend`ファイルと正面・側面のレンダーが作られる。既存ファイルを上書きせず、すでに出力ファイルがある場合は停止する。

## 変更履歴

- 2026-12-26: 初回登録

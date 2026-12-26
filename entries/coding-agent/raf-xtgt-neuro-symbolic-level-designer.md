---
name: "Neuro Symbolic Game Level Designer"
genre: "coding-agent"
url: "https://github.com/raf-xtgt/neuro-symbolic-level-designer"
repo: "raf-xtgt/neuro-symbolic-level-designer"
license: "MIT"
stars: 0
language: "Python"
created: "2026-09-26"
updated: "2026-09-27"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 85931
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された精度、処理時間、AI呼び出し回数、検証結果はリポジトリ作者の報告であり、独立した実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136824361474785549"]
fetched_at: "2026-12-26T21:01:10.303961+00:00"
---

# Neuro Symbolic Game Level Designer

## 出来ること

- 自然言語のレベル説明と任意の等角投影スプライトシートから、Tiled形式のマップ（`level.tmj`）、Flame（Dart）用の型付きレベルローダー、6項目の検証レポートを含むレベル一式を生成する。READMEでは、ブラウザーで生成レベルを試せる機能も説明されている。

## 目的・背景

- READMEによると、素材の切り分け・分類、マップ作成、ローダー実装を分け、AIは画像の理解、レベル計画、敵の振る舞い設計に使い、正確さが必要な配置や検証は決定的なコードで行う設計。

## 依存関係

- README記載の構成は、フロントエンドとゲームがFlutter web、Flame 1.38、flame_tiled。バックエンドがPython 3.12、FastAPI、LangGraph、Pydantic、OpenCV、Pillow、Jinja2。AIエージェントはVertex AI経由のGemini。

## 実行条件

- READMEは、ブラウザーでのデモ利用と、生成バンドルをFlame（Dart）ゲームに取り込む用途を説明している。ローカルでリポジトリを実行するための具体的な環境構築手順や必要なアカウント・認証条件は、提示されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、プロンプトを入力し、必要なら等角投影スプライトシートをアップロードする。素材の解析・カタログ化後、部屋グラフを計画し、アルゴリズムでタイル配置を生成、検証する。READMEは標準Tiledマップ、Flameローダー、検証レポートを出力物として挙げている。

## 変更履歴

- 2026-12-26: 初回登録

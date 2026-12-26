---
name: "RuiC Card Skill"
genre: "coding-agent"
url: "https://github.com/HRuiCcc/RuiC-card-skill"
repo: "HRuiCcc/RuiC-card-skill"
license: "unknown"
stars: 769
language: "JavaScript"
created: "2026-09-07"
updated: "2026-11-01"
forks: 63
open_issues: 16
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 4049
archived: false
flags: ["unverified"]
risk_notes: "READMEの演示はDeepSeek V4.1 Flashによるものと記載されていますが、手順や機能の独立検証は未実施です。README記載の依存条件はPython 3.9+、Pillow、Node.js/npm、多模態モデルです。验收スクリプトにはChromium系ブラウザーも必要です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/51mplicity/status/2124212578746352062"]
fetched_at: "2026-12-26T16:23:57.460427+00:00"
---

# RuiC Card Skill

## 出来ること

- READMEによると、自然言語の指示または参考画像から、主体・背景・線画・文字の4層画像を用意し、Blenderで層ごとの奥行きを持つカードシーンを作成して、Three.jsのブラウザー表示用ビューアへ出力します。成果物として `card.blend`、透明PNG、`card-config.json`、レンダー画像が記載されています。ビューアには回転、裏返し、各種スライダー、スマートフォン向けレイアウトがあるとREADMEは説明しています。

## 目的・背景

- READMEは、ホログラム風のカードをブラウザー上で見られるようにし、Blenderプロジェクトも編集可能な形で出力する汎用Agent Skillと説明しています。Blenderの材質ノードとWeb側のshaderでUV計算を揃え、視差と視点に応じたホログラム表現を再現する設計が記載されています。

## 依存関係

- README記載の必要条件は、多模態モデル（画像生成と画像確認が可能）、Python 3.9以上、Pillow、Node.js、npmです。自動検証スクリプトを使う場合はChromium系ブラウザーも必要です。Blenderは公式ポータブル版をプロジェクト内へ自動取得する設計とされています。

## 実行条件

- READMEでは、Skillをホストのskillsディレクトリへ配置し、自然言語の指示または参考画像を与えて実行する手順を案内しています。流水線は4層画像と設定を用意し、Blenderでシーンを作成してWebビューアを出力する流れです。READMEはmacOS、Windows、Linuxでの検証スクリプト実行を記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Skillをホストのskillsディレクトリに配置します。2. 画像生成と画像確認ができる多模態モデル、Python 3.9以上とPillow、Node.js/npmを用意します。3. 作りたいカードを文章で指示するか参考画像を渡します。4. Skillの手順に従って4層画像、設定、Blenderシーン、Webビューアを生成します。READMEはBlenderポータブル版のプロジェクト内取得と、検証スクリプトによるブラウザー操作確認も説明しています。

## 変更履歴

- 2026-12-26: 初回登録

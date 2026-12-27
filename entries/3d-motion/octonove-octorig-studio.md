---
name: "OctoRig Studio"
genre: "3d-motion"
url: "https://github.com/Octonove/octorig-studio"
repo: "Octonove/octorig-studio"
license: "MIT"
stars: 32
language: "JavaScript"
created: "2026-11-15"
updated: "2026-12-27"
forks: 6
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 14
size_kb: 122386
archived: false
flags: ["unverified"]
risk_notes: "投稿文はUniRigとの連携を述べているが、READMEには記載がないため確認できない。README記載の音声付きキャラクター生成は英語またはスペイン語、録音最大26秒。READMEは実行環境・機能を説明しているが、独立した実機検証結果は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2131757212649611566"]
fetched_at: "2026-12-27T08:40:08.518344+00:00"
---

# OctoRig Studio

## 出来ること

- 静的な2脚キャラクターに52ボーンの骨格とidle、wave、run、jump、punch、approachの6クリップを追加する。既存リグ付きキャラクターへの動作追加、別キャラクター間のアニメーション転送、Blenderで編集できる.blendとアクションごとのGLB出力にも対応するとREADMEに記載。キャラクターと録音から音声付き動画およびアニメーション済みGLBを生成する機能も説明されている。

## 目的・背景

- 静的または既存リグ付きのキャラクターに動作を付け、Blender等で後編集できる素材として出力する用途。READMEはゲーム向けリギングや、音声に合わせてキャラクターを動かす用途を掲げている。

## 依存関係

- Python 3.11以降、Node.js 22.16以降、FFmpeg、Chrome・Edge・Chromiumのいずれか。READMEのインストール手順はPythonパッケージを[vision]付きで導入し、octoluzでnpm ciを実行する。リギング機能はPythonとNode.jsが必要と記載。

## 実行条件

- READMEによればローカルマシン上で動作し、アカウント不要。基本例は `python -m octorig rig hero.glb`。音声付き生成の入力はGLBと録音で、README記載の録音条件は英語またはスペイン語、最大26秒。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/Octonove/octorig-studio`、`cd octorig-studio`、`python -m pip install -e ".[vision]"`、`npm ci --prefix octoluz`。静的キャラクターをリギングする場合は `python -m octorig rig hero.glb`。詳細なオプションはリポジトリのdocs/RIGGING.mdを参照。

## 変更履歴

- 2026-12-27: 初回登録

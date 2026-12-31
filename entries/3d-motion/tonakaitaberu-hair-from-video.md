---
name: "hair-from-video"
genre: "3d-motion"
url: "https://github.com/tonakaitaberu/hair-from-video"
repo: "tonakaitaberu/hair-from-video"
license: "MIT-0"
stars: 35
language: "JavaScript"
created: "2026-12-28"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 6747
archived: false
flags: ["unverified"]
risk_notes: "READMEの動作・IoU値は作者による1本の動画での報告で、独立検証ではない。READMEの条件ではWindows、GPU、Google Chrome、Python（numpy、scipy、opencv-python）、Node.js 22以上、Claude Code、カメラ固定かつ人物が1周する192コマ以上の動画が必要。姿勢や髪が途中で動く動画は使用できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138469944471789928"]
fetched_at: "2026-12-31T13:19:59.611030+00:00"
---

# hair-from-video

## 出来ること

- 人物が1周する360度動画から、毛束、3段のヘアカード、細い毛、浮き毛を重ねたドール風の髪のGLBを作成する。顔や体は作らない。元動画と並べて確認できる日本語・英語の比較ビューワで毛を調整し、GLBを保存できる。

## 目的・背景

- まとまった毛束に細い毛筋やほつれを重ね、ドールのウィッグ風の髪を作る。

## 依存関係

- README記載: Claude Code、Python（numpy、scipy、opencv-python）、Node.js 22以上。描画にthree.js、確認にPlaywrightとOpenCVを使う。READMEでは同梱のthree.jsはMIT、PlaywrightはApache 2.0と記載。

## 実行条件

- README記載: Windows、GPU、Google Chromeが必要。カメラを固定し、人物が1周する192コマ以上の動画を用意する。途中で姿勢や髪が動く動画は使えない。`python` と `node` コマンドで起動できること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PowerShellで `git clone https://github.com/tonakaitaberu/hair-from-video.git "$HOME\.claude\skills\hair-from-video"`、続けて `pip install -r "$HOME\.claude\skills\hair-from-video\requirements.txt"` を実行する。Claude Codeに動画の場所を添えて髪の作成を依頼する。GPUを指定する場合は `HAIR_GPU` に名前の一部を設定する。詳細なコマンドと判断基準はリポジトリの `SKILL.md` を参照。

## 変更履歴

- 2026-12-31: 初回登録

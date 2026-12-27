---
name: "横版像素角色动画 Skill"
genre: "coding-agent"
url: "https://github.com/P40-traveler/2Danimation-skill"
repo: "P40-traveler/2Danimation-skill"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEではCodex上のGPT-6.2・GPT-6.3系列でテストしたと述べている。他のAgentやモデル環境は未テスト。MITNC-1.0の権利・制限はREADME記載の範囲を確認し、利用時にLICENSE本文も参照すること。 GitHub APIでライセンスを確認できていません。"
stars: 41
forks: 1
open_issues: 0
size_kb: 37568
language: "Python"
created: "2026-12-02"
updated: "2026-12-21"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131290386786312621"]
fetched_at: "2026-12-27T19:37:33.269167+00:00"
---

# 横版像素角色动画 Skill

## 出来ること

- キャラクター参照画像、透明ピクセル母版、または分割済み部品から横版ゲーム向けキャラクターアニメーションを作るSkill。READMEによると、髪・衣服・四肢・道具を再利用可能な部品に分け、向きの変更で見える部分を補い、骨格でポーズを付ける。原速プレビュー、透明PNG連番、スプライトシートを出力でき、フレームごとの時間・変位・イベントデータも付けられる。

## 目的・背景

- ピクセルキャラクターの部品を再利用して、横版ゲーム向けの動きを制作するCodex Skill。完成済みの透明ピクセル母版がある場合は、部品分解から始められる。

## 依存関係

- READMEの導入手順では、レンダリングに使うPython環境へnumpyとPillowをインストールする。

## 実行条件

- READMEではCodexで対象プロジェクトを開いて使う手順を案内している。テスト環境としてGPT-6.2およびGPT-6.3系列を挙げ、他のAgentやモデル環境は未テストとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリからZIPを取得して展開し、SKILL.mdを含むpixel-sideview-char-animフォルダー全体を対象プロジェクトの.agents/skills/へコピーする。レンダリング用Python環境で `python -m pip install numpy Pillow` を実行する。Codexで対象プロジェクトを開き、参照画像を添えて母版作成や動作を指示する。完成済みの透明ピクセル母版があれば添付し、部品分解から始める。

## 変更履歴

- 2026-12-27: 初回登録

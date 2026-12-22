---
name: "Muse Hot Dance Director"
genre: "prompt-design"
url: "https://github.com/jiajinchen211320-alt/muse-hot-dance-director"
repo: "jiajinchen211320-alt/muse-hot-dance-director"
flags: ["unverified"]
risk_notes: "再生数やフォロワー増加は作者の報告であり、テンプレートによる効果は独立に確認されていない。Museの具体的な対応バージョンと利用料金は不明。"
stars: 114
forks: 20
open_issues: 0
size_kb: 1936
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Cameronuw5t/status/2134833918503526878"]
fetched_at: "2026-12-21T08:19:17.555014+00:00"
---

# Muse Hot Dance Director

## 出来ること

- 参考画像と一文のアイデアから、10秒・9:16・24fpsの縦動画向けプロンプトを設計するSkill。固定カメラ、衣装などの特徴、動作の時間配分を指定し、検収リストと既知のリスクを出力する。

## 目的・背景

- 参考画像との一貫性を保つため、構図と人物の特徴を先に固定する。作者は冒頭・見せ場・接近・終端の抽出フレームで逸脱を確認する方法を紹介している。

## 依存関係

- Agent Skills対応ツールを利用する。READMEには抽出フレーム確認用のPythonスクリプトが列挙されている。追加パッケージの要件は不明。

## 実行条件

- SKILL.mdを入口として、対応ツールのskillsディレクトリに配置する。OSや実行環境の詳細な制約はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてskillsディレクトリに配置する。参考画像を添え、例えば「熱舞导演 skillを使い、126 BPMのテニスウェアの動画プロンプトを作成」と指示する。出力されたプロンプトと検収リストを確認し、生成後は指定場面のフレームを照合する。

## 変更履歴

- 2026-12-22: 初回登録

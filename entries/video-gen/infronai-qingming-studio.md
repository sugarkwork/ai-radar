---
name: "Qingming Studio · 汴河片场"
genre: "video-gen"
url: "https://github.com/InfronAI/Qingming-Studio"
repo: "InfronAI/Qingming-Studio"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 130645
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/CY160909/status/2134083037994643667"]
fetched_at: "2026-12-22T22:53:29.831625+00:00"
---

# Qingming Studio · 汴河片场

## 出来ること

- READMEによると、付属素材からストーリー版・長巻版の動画を組み立て、台詞ごとの音量を調整できます。また、9場面のBlenderシーンを再構築して、キャラクターの動きやキーフレームを確認できます。プロジェクトにはオフラインで確認できる練習ページも含まれます。

## 目的・背景

- 《清明上河图》に着想を得たオリジナルアニメーション制作工程を、分鏡・对白、声画編集、三维表演の3つのSkillに分けて練習できるプロジェクトです。登場人物と对白はオリジナルのフィクションで、普通話音声はAI合成とREADMEに記載されています。

## 依存関係

- 分鏡・对白の操作にはPython 3.9以上、声画編集の動画合成にはFFmpegとffprobe、三维表演にはBlender 4.5 LTSが必要とREADMEに記載されています。CodexへのSkill導入は任意です。

## 実行条件

- READMEの手順は、リポジトリを取得して `Qingming-0.6-Skills` ディレクトリでコマンドを実行する構成です。練習ページは `index.html` をブラウザで開いて利用できます。READMEはツールがオフラインで動作すると説明しています。

対応言語: READMEは中国語と英語の字幕を提供すると記載。对白音声は普通話のAI合成と説明されています。日本語対応はREADMEから確認できません。（出典: https://github.com/InfronAI/Qingming-Studio）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `Qingming-0.6-Skills` に移動し、`python3 run.py check ../Reels`、`python3 run.py plan --out my-plan`、`python3 run.py demo --audio-only --out my-mix` を実行します。Blenderで場面を試す場合は、Blenderを用意して `python3 run.py stage pact --still 184 --out willow` を実行します。コマンドと出力例は添付READMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録

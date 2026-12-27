---
name: "muse-digital-human"
genre: "video-gen"
url: "https://github.com/towardsyoung/muse-digital-human"
repo: "towardsyoung/muse-digital-human"
license: "unknown"
stars: 45
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
forks: 15
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 852
archived: false
flags: ["unverified"]
risk_notes: "READMEの効果比較と実測結果は作者の記載であり、独立検証は未確認。READMEにはライセンス情報がなく、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2136796753034883459"]
fetched_at: "2026-12-27T03:28:14.667791+00:00"
---

# muse-digital-human

## 出来ること

- READMEによると、Meta Muse内で単独人物の複数区間の口播動画を制作するSkill。人物画像と台詞を入力し、分鏡案、動画生成、区間ごとの検査、接合チェック、色調整と連結を行う手順が示されている。READMEは、同一画像による区間アンカー、音声条件の固定、台詞の逐字検証、抽帧・接合確認、Lab 3D LUTによる色調整を特徴として説明する。これらの効果はREADME記載であり、独立実測は確認していない。

## 目的・背景

- READMEは、単回生成で起きるとする人物・音声の変化や台詞の欠落、複数区間の接合時の色差などに対し、生成前確認と区間別検査を組み合わせる制作手順を提示している。改善効果の比較は作者の主張として記載されている。

## 依存関係

- README記載では、付属の koubo_tools.py はPython標準ライブラリとffmpeg/ffprobeを利用し、Python 3.9以上が必要。Skill全体がMuse内蔵の media.generate_video（Muse Video）を呼び出すと説明されている。

## 実行条件

- READMEの手順では、MuseにGitHub URLからSkillを取得・インストールさせ、Museで新しい「旁聊」を開いて人物画像と口播台本を渡す。生成前に分鏡や設定を確認し、逐段または一括生成を選ぶ。READMEはMuse Videoの1区間あたり4〜30秒と記載。実際の利用可否やアカウント条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1) Museに「https://github.com/towardsyoung/muse-digital-human から取得・インストール」と指示する。2) 新しい旁聊を作成し、人物シーン画像と台本を送る。3) 分鏡、台詞の逐字確認、画角・姿勢、各区間のプロンプト、生成回数の予算を確認し、逐段または一括生成を選ぶ。付属スクリプト例として `python3 scripts/koubo_tools.py validate-storyboard storyboard.json --script-file script.txt`、`inspect-clip shots/01/raw.mp4`、`check-seam shots/01/video.mp4 shots/02/video.mp4 --out-image seams/seam_01_02.png`、`concat final.mp4 shots/01/video.mp4 shots/02/video.mp4 --trim-seam-still 0.15 --audio-fade-ms 15` が示されている。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Better Muse Vid Gen"
genre: "video-gen"
url: "https://github.com/realyoking/Better-Muse-Video-Generate-Skill"
repo: "realyoking/Better-Muse-Video-Generate-Skill"
license: "MIT"
stars: 45
language: "Shell"
created: "2026-12-12"
updated: "2026-12-13"
forks: 5
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 71
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「無料」「APIキー不要」「品質向上」はREADMEで確認できません。READMEにある機能・効果は作者の説明であり、独立した実機検証ではありません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/beautysheep1/status/2135765373735845992"]
fetched_at: "2026-12-24T04:59:43.187796+00:00"
---

# Better Muse Vid Gen

## 出来ること

- READMEによると、動画生成前に台本、各ビートの時間、各ショットのカメラ移動を提示して承認を求めます。参照画像がない場合は先に確認し、正面・側面・背面のキャラクターシートと声・衣装・キャラクター情報を作成すると説明しています。10秒を超える動画は約10秒のパートに分け、直前パートの最終フレームとテキストプロンプトを使って連結し、最後に結合する構成です。キャラクターや場所の一貫性を確認してから納品する手順も記載されています。これらはREADMEに記された作者の説明です。

## 目的・背景

- 作者は、動画生成をモデル任せにせず、全体の計画を先に立ててから生成・連結・確認することで、意図した演出を行うためのMuse向けスキルとして説明しています。

## 依存関係

- READMEでは、scripts内のスクリプトに必要なものとしてPATH上のffmpegを挙げています。

## 実行条件

- READMEの手順では、このリポジトリをMuseのcustom-skillsフォルダへcloneするか、ZIPを展開して同じ場所に配置します。ビルド手順は不要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のclone例：`git clone https://github.com/realyoking/Better-Muse-Video-Generate-Skill.git ~/workspace/custom-skills/better-muse-vid-gen`。配置後、Museに動画作成を依頼すると、曖昧な点の確認、台本とショットごとの時間・運鏡の提示、承認後の生成・連結・結合、キャラクターと場所の一貫性確認を行うと説明されています。

## 変更履歴

- 2026-12-24: 初回登録

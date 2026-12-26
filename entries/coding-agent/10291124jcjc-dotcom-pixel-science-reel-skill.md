---
name: "Pixel Science Reel Skill"
genre: "coding-agent"
url: "https://github.com/10291124jcjc-dotcom/pixel-science-reel-skill"
repo: "10291124jcjc-dotcom/pixel-science-reel-skill"
license: "unknown"
stars: 56
language: "Python"
created: "2026-12-01"
updated: "2026-12-01"
forks: 7
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 9295
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・画質・出力仕様は配布者の説明に基づき、独立した実行確認は未実施。実用性と再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132536102208565335"]
fetched_at: "2026-12-26T14:47:42.931800+00:00"
---

# Pixel Science Reel Skill

## 出来ること

- READMEによると、Antigravity向けスキルとして、1080×1920・30fpsの16-bit風ピクセルアートによる科学・医療解説Reelを制作する構成です。storyboard.jsonを使った4種の仕組みプリセット、フレーム合成、任意の外部動画クリップとの合成、内蔵BGMと効果音、コンタクトシート生成、投稿文生成が説明されています。これらはREADME上の説明で、動作は未確認です。

## 目的・背景

- 日常科学・医療の仕組みを短い縦型ピクセルアート動画で説明する制作パイプラインとして公開されています。READMEは、ベース画像を使った絵柄の一貫性と、低解像度キャンバスを整数倍拡大する方式を特徴として挙げています。

## 依存関係

- READMEに記載された導入条件はPython 3.10以上、PATH上のFFmpeg、およびrequirements.txtの依存パッケージです。

## 実行条件

- README記載の例では、依存パッケージをインストール後、engine.pyとqa_verify.pyをexamples/mosquito_biteプロジェクトに対して実行します。Antigravityで使う場合はリポジトリを指定のskillsディレクトリに配置する手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、Python 3.10以上とFFmpegを用意してpip install -r requirements.txtを実行します。付属例はpython .agents/skills/pixel-science-reel/scripts/engine.py --project examples/mosquito_bite、続けてpython .agents/skills/pixel-science-reel/scripts/qa_verify.py --project examples/mosquito_biteでレンダリングとコンタクトシート生成を行う説明です。

## 変更履歴

- 2026-12-26: 初回登録

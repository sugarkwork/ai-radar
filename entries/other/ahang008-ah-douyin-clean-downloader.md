---
name: "ah-douyin-clean-downloader"
genre: "other"
url: "https://github.com/ahang008/ah-douyin-clean-downloader"
flags: ["unverified"]
risk_notes: "ライセンスは不明。依存パッケージとOS要件は添付READMEに明記されていない。作者によると、映像に焼き込まれたロゴや字幕は除去できず、バッチ文字起こしは個別の聴取校正を受けていない。意味校正・改稿には追加のモデル利用量が必要。 GitHub APIでライセンスを確認できていません。"
repo: "ahang008/ah-douyin-clean-downloader"
stars: 260
forks: 41
open_issues: 0
size_kb: 465
language: "Python"
created: "2026-09-21"
updated: "2026-11-14"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2135673518075297828"]
fetched_at: "2026-12-23T10:04:00.158518+00:00"
---

# ah-douyin-clean-downloader

## 出来ること

- READMEによると、単一動画の原音声・映像を再エンコードせず保存できる。博主の公開作品を原動画、機械文字起こしのMarkdown・SRT、認識証拠とともに保存し、指標表と索引を生成する。中断後の再開にも対応するとされる。

## 目的・背景

- Codex Skillとして、権利を持つ公開動画の保存と文字起こし、既存資料庫の口語原稿への一括改稿を支援する。対象機能版はv0.6.0。

## 依存関係

- Codexを利用する。意味校正と改稿には追加のモデル利用量が必要。公開作品の収集では公式Web SDKを使用するとREADMEに記載されている。個別の依存パッケージとバージョンは不明。

## 実行条件

- 自分の作品または利用許諾を得た公開コンテンツに限定。OSや必要なPythonバージョンはREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではCodexに「安装这个 Skill：https://github.com/ahang008/ah-douyin-clean-downloader」と渡す方法を案内している。保存時は公式動画リンクまたは完全な共有口令を渡す。文字起こしには「提取逐字稿」を添える。一括処理には博主のホームページまたは共有名刺を渡し、「全部作品/整号下载转写」と指定する。

## 変更履歴

- 2026-12-23: 初回登録

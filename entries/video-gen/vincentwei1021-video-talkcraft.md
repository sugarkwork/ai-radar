---
name: "video-talkcraft"
genre: "video-gen"
url: "https://github.com/Vincentwei1021/video-talkcraft"
repo: "Vincentwei1021/video-talkcraft"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはPolyForm Noncommercialを示していますが、ライセンス本文は今回の資料に含まれていないため、利用条件の詳細は未確認です。 GitHub APIでライセンスを確認できていません。"
stars: 2698
forks: 270
open_issues: 6
size_kb: 34915
language: "HTML"
created: "2026-08-22"
updated: "2026-12-05"
archived: false
commits_30d: 28
commits_90d: 95
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/naka_1717/status/2120782156029178250"]
fetched_at: "2026-12-05T23:19:05.003662+00:00"
---

# video-talkcraft

## 出来ること

- READMEでは、Claude Code/Codex向けの口播動画制作agent skillと説明されています。口播稿と完成済み配音を入力し、字級タイムスタンプの整列、SHOTBOOK分鏡の作成、Remotionによる動画レンダリングを行うと作者は説明しています。108枚の動效配方カードや作業用スクリプトも掲載されています。これらはREADMEに記載された機能説明で、独立した動作確認ではありません。

## 目的・背景

- READMEでは、口播動画の動效制作を支援し、動效のタイミングを音声に合わせることを目的として説明しています。字幕、動態字卡、証拠画像、カメラ移動、効果音などを含む動画を制作する構成とされています。

## 依存関係

- README記載の環境はNode.js 18以降、Python 3.10以降、ffmpegです。CPUでのタイムスタンプ整列にはPythonパッケージ（zhconv、pypinyin、sherpa-onnx、soundfile、numpy）が挙げられ、初回にFireRedASR2-CTCモデルをダウンロードすると記載されています。任意のFish Audio配音にはrequests、python-dotenvとAPIキーが必要です。

## 実行条件

- READMEの最短導入例は、Claude Code/CodexからリポジトリURLを指定する方法、skills CLI、またはgit clone後にskillディレクトリへリンクする方法です。RemotionレンダリングにはNode.js 18以降、CPUタイムスタンプ整列にはPython 3.10以降と記載されています。Fish Audioを使う場合はAPIキーを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例：`npx skills add Vincentwei1021/video-talkcraft`。またはリポジトリをcloneし、`~/.claude/skills/video-talkcraft`もしくは`~/.codex/skills/video-talkcraft`へリンクします。利用時は口播稿と完成済み音声を用意し、agentに動画制作を依頼します。任意のFish Audio配音では、依存パッケージを入れ、`.env`に`FISH_AUDIO_API_KEY`を設定し、`script.json`を用意してREADME記載の`python3 scripts/tts_fishaudio.py ...`コマンドを実行します。

## 変更履歴

- 2026-12-05: 初回登録

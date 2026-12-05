---
name: "explainroo"
genre: "video-gen"
url: "https://github.com/vincentsch/explainroo"
repo: "vincentsch/explainroo"
license: "MIT"
stars: 1590
language: "JavaScript"
created: "2026-09-25"
updated: "2026-11-30"
forks: 170
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10087
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/naka_1717/status/2120782156029178250"]
fetched_at: "2026-12-05T23:20:40.493083+00:00"
---

# explainroo

## 出来ること

- 公式READMEによると、explainrooはAIエージェント向けの解説動画ツール。エージェントがscript.mdにナレーション原稿、scenes.jsに描画内容を書くと、音声・タイミング・描画を組み合わせたMP4を生成する。READMEは、字幕ファイル、YouTubeチャプター、カバー画像の出力、レイアウトや音声のチェックも説明している。別途、任意の動画ファイルの検査や、録画を発話内容に沿ってカットする機能も記載されている。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、Claude CodeやCodexなどのAIエージェントが解説動画を作成・確認できるようにするツールと説明している。動画の音声、タイミング、レンダリングは利用者のコンピューター上で動くと記載されている。

## 依存関係

- README記載の構成要素は、音声合成にKokoro（または任意でElevenLabs、Cartesia、録音音声）、発話タイミング推定にWhisper、描画にChrome、動画の結合にffmpeg。

## 実行条件

- READMEはnpx --yes explainrooで導入・実行できると案内している。基本の音声・タイミング・音楽・レンダリングはローカルで動き、アカウントやAPIキーなしで動画を作れるとの説明がある。外部音声サービスなどを使う場合は別途サービスのキー等が必要になる。OSや個別の依存関係の詳細条件は、確認したREADME抜粋では特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内: AIエージェントに「Make me a short explainer video about [your topic]. Use explainroo for it: run npx --yes explainroo docs and follow what it prints.」と指示し、角括弧内を説明したい題材に置き換える。READMEによれば、エージェントがセットアップ、動画作成、確認を行い、MP4を出力する。

## 変更履歴

- 2026-12-05: 初回登録

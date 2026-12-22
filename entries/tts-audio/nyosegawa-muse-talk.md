---
name: "muse-talk"
genre: "tts-audio"
url: "https://github.com/nyosegawa/muse-talk"
repo: "nyosegawa/muse-talk"
license: "Apache-2.0"
stars: 18
language: "TypeScript"
created: "2026-12-22"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1351
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順の実用性と再現性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/sep_is_heim/status/2135378572349153721"]
fetched_at: "2026-12-22T20:55:30.796874+00:00"
---

# muse-talk

## 出来ること

- Museのスペース用テンプレートと、スペースを組み立てるエージェント向け手順書を提供します。Museのエージェントがキャラクターとして返事を書き、文ごとに感情を付けます。音声はirodori-cpuで生成し、準備が間に合わない文は予備のchibi-ttsで読み上げます。顔アイコンは基準画像からMuseの画像生成で作成し、感情に合わせて切り替えるとREADMEに説明されています。

## 目的・背景

- Museに頼むだけで、自分のキャラクターと声で話せるスペースを作るためのテンプレートと手順書です。

## 依存関係

- READMEによると、音声生成にirodori-cpuとIrodori-TTSモデルを使い、予備の音声にchibi-ttsを使います。これらのモデルにはそれぞれのライセンスがあると記載されています。

## 実行条件

- READMEには、irodori-cpuは返事を書くエージェントと同じVMで動作し、VMの再起動で停止するとあります。モデルのダウンロードを含む具体的な環境要件や対応OSは、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Museに「https://github.com/nyosegawa/muse-talk を clone して(あれば pull して)、skills/muse-talk/SKILL.md に従って、わたしの話し相手のスペースを作って」と頼み、名前・見た目・性格・声を指定します。キャラクター画像を添付すると、その絵をもとに顔アイコンを作ると説明されています。READMEは、irodori-cpuと約1.7 GBのモデルを入れ、顔アイコンと声の候補を用意してスペースを作る流れを述べています。

## 変更履歴

- 2026-12-22: 初回登録

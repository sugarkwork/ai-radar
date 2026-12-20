---
name: "Mirli"
genre: "tts-audio"
url: "https://github.com/mirli-ai/soundbox"
repo: "mirli-ai/soundbox"
stars: 427
forks: 41
open_issues: 8
size_kb: 649817
language: "TypeScript"
created: "2026-10-13"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/Maxdkhye/status/2134639995927548055"]
fetched_at: "2026-12-20T21:48:47.206680+00:00"
---

# Mirli

## 出来ること

- READMEによると、効果音・環境音をWAVで生成し、音楽生成、音声合成、声の複製、マルチトラック編集も行える。49のMCPツールを提供。保存時に無音・クリッピング・過大レベルを検査し、不良テイクは新しいシードで一度再生成する。再失敗時はラベル付きで保存する。実用性・再現性は未検証。

## 目的・背景

- ゲームの効果音や台詞などをローカルで制作し、MCP対応エージェントから操作するための音声制作環境。旧称はSoundbox。

## 依存関係

- 生成には対応する音声モデルを使用する。READMEではモデルごとのライセンスをダウンロード前に表示すると説明。音声と台本の照合には文字起こしモデルが必要。モデルの利用条件は個別に確認する。

## 実行条件

- READMEではモデルを自分のコンピューターで実行し、オフラインで利用可能と説明。アカウントやクレジットは不要。データは ~/.mirli のSQLiteファイルとWAVフォルダーに保存される。CPUのみでの動作条件は提供READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SFX画面で素材・動作・空間を文章で指定し、長さを設定してGenerateを選択する。生成結果を再生し、Libraryでモデルとライセンスを確認する。エージェント連携の設定詳細はREADMEが参照する docs/MCP.md を参照。

## 変更履歴

- 2026-12-20: 初回登録

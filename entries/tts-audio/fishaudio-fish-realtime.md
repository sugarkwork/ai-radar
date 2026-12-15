---
name: "Fish Realtime"
genre: "tts-audio"
url: "https://github.com/fishaudio/fish-realtime"
repo: "fishaudio/fish-realtime"
license: "unknown"
stars: 137
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
forks: 11
open_issues: 2
commits_30d: 44
commit_cadence: "daily"
commits_90d: 44
size_kb: 3417
archived: false
flags: ["unverified"]
risk_notes: "READMEはATDを「Multilingual」と説明するが、対応言語の一覧や日本語対応は確認できない。ローカル実行に必要なハードウェアなどの詳細条件もREADMEには記載されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2132600932290695618"]
fetched_at: "2026-12-15T11:42:10.948672+00:00"
---

# Fish Realtime

## 出来ること

- READMEによると、Realtime1-Mini-Thinkerは音声を中間のASR文字起こしなしで逐次処理し、応答文やツール呼び出しを出力する。ATDは320 msごとに会話ターンの状態を判定する。READMEは、これらを用いる小規模な全二重音声エージェントの参照実装を`realtime/`に案内している。

## 目的・背景

- READMEは、音声を文字起こししてからLLMに渡す方式では音声情報が失われるという課題を挙げ、音声を直接扱う推論モデルとストリーミングのターン検出モデルを紹介している。これは配布者による説明であり、独立した実測結果としては扱わない。

## 依存関係

- READMEは自前ホストでの音声合成にFish Speechとの組み合わせを案内し、推論・配信フレームワークとしてvLLM-OmniとSGLang-Omniを挙げている。個別構成の依存パッケージ一覧はREADMEから確認できない。

## 実行条件

- モデルはRealtime1-Miniが35B-A3B（3B active）と因果エンコーダ、ATDが4B backboneと0.6B因果エンコーダ。READMEはGPUセッションキャッシュなどの配信構成に言及するが、必要GPUやメモリなどの実行条件は示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには具体的なセットアップや実行コマンドはない。重みの配布先としてHugging FaceのRealtime1-MiniコレクションとATDリポジトリ、構成例として`realtime/`を案内している。詳細はREADMEからリンクされた技術レポートおよび各実装資料を参照する。

## 変更履歴

- 2026-12-15: 初回登録

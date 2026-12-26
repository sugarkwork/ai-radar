---
name: "TaoMate-FVSR"
genre: "video-gen"
url: "https://github.com/TaoLiveAIGC/TaoMate-FVSR"
repo: "TaoLiveAIGC/TaoMate-FVSR"
license: "Apache-2.0"
stars: 232
language: "Python"
created: "2026-11-02"
updated: "2026-12-12"
forks: 25
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 11
size_kb: 1102247
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるLinux＋H20での実行条件、約14.975 GiBのVRAM使用量、Windowsおよび16 GB GPUの検証状況、ComfyUIのノード数と中国語ガイドの内容は、確認できたREADME本文では裏付けられない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/haishenling/status/2136669291877433457"]
fetched_at: "2026-12-26T13:59:57.054768+00:00"
---

# TaoMate-FVSR

## 出来ること

- READMEによると、音声・まばらな視覚参照・生成済みフレーム履歴を条件に顔動画を復元する。元の音声を使った復元に加えて、差し替えた音声に合わせた口元の映像生成に対応すると説明されている。全動画向けの処理はDWPoseによるクロップ、顔復元、色・マスクのブレンド、元画面への合成で構成される。

## 目的・背景

- 顔動画の復元で、元音声に沿う処理と差し替え音声に沿う映像生成を扱うプロジェクト。READMEは、単独推論ランタイムをmainブランチに、ComfyUI連携をcomfyuiブランチに分けていると案内している。

## 依存関係

- README本文で確認できる処理要素はDWPoseによるクロップ、顔復元、色・マスクのブレンドと合成。モデル重みは別途ダウンロードし、入力メディアはローカルで用意する。依存ライブラリの全一覧は確認できた本文に含まれていない。

## 実行条件

- READMEは1×／2×推論を案内し、モデルを512×512または1024×1024で実行した後、合成前に512×512へ戻すとしている。出力シーンは元の寸法を保つ。具体的なOS・GPU要件は確認できた本文では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、mainブランチの単独推論ランタイムまたはcomfyuiブランチの連携を選び、モデル重みを別途用意してローカル入力メディアを与える。詳細な導入・推論手順はREADME内のTechnical GuideおよびComfyUIガイドへのリンク先に分かれており、ここで確認できた本文だけでは具体的なコマンドまでは確認できない。

## 変更履歴

- 2026-12-26: 初回登録

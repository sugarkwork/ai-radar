---
name: "ComfyUI-MiniMaxH3-PrefixStream"
genre: "video-gen"
url: "https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream"
repo: "knoic/ComfyUI-MiniMaxH3-PrefixStream"
license: "MIT"
stars: 260
language: "Python"
created: "2026-09-07"
updated: "2026-11-09"
forks: 36
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 854
archived: false
flags: ["unverified"]
risk_notes: "長尺動画への接続や音声継続の品質はREADME上の説明であり、実際の生成結果・聴感は未確認です。READMEはNative Masked AVの既定設定や対応フレーム長を説明していますが、再現性は独立確認されていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/PixelAigc/status/2129963818218557735"]
fetched_at: "2026-12-08T08:33:23.354450+00:00"
---

# ComfyUI-MiniMaxH3-PrefixStream

## 出来ること

- MiniMax H3向けComfyUIノード群。READMEは、過去クリップのlatentを選択して次の区間の文脈として引き継ぐ長尺動画生成フロー、動画・音声の遮罩による保護、クリップの保存・選択、重複部分の裁切と結合を説明しています。機能・効果はREADMEの記載に基づき、生成品質は確認していません。

## 目的・背景

- 短い動画区間を生成・保存し、選んだ過去区間を次の区間へ引き継いで長尺動画を組み立てるためのノードスイートです。READMEによれば、既存のMiniMax H3ワークフローを維持し、継続生成に必要なノードを追加する設計です。

## 依存関係

- READMEに記載のインストール手順は `pip install -r requirements.txt` です。低メモリ長尺出力のディスクストリーム機能にはFFmpegが必要とされています。各依存パッケージの内容はREADMEからは確認できません。

## 実行条件

- READMEはComfyUIの `custom_nodes` 配下への配置、依存関係のインストール、ComfyUIの再起動を案内しています。プラットフォーム欄にはWindowsとLinuxが記載されています。ハードウェア要件や対象ComfyUI/MiniMax H3のバージョン条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `cd ComfyUI/custom_nodes` → `git clone https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream.git` → `cd ComfyUI-MiniMaxH3-PrefixStream` → `pip install -r requirements.txt` → ComfyUIを再起動します。通常の継続ではContinuation Configで既定のNative Masked AVを選び、continuation_framesを設定し、Clip Bin Pickerで過去クリップを選択してlatentと尾帧を次段へ接続します。READMEは39フレームを既定値と説明し、音声品質の実生成確認は未完了と明記しています。

## 変更履歴

- 2026-12-08: 初回登録

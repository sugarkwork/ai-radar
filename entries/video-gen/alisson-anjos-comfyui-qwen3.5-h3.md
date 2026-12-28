---
name: "ComfyUI-Qwen3.5-H3"
genre: "video-gen"
url: "https://github.com/alisson-anjos/ComfyUI-Qwen3.5-H3"
repo: "alisson-anjos/ComfyUI-Qwen3.5-H3"
license: "GPL-3.0"
stars: 25
language: "Python"
created: "2026-11-24"
updated: "2026-11-25"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 23
size_kb: 27640
archived: false
flags: ["unverified"]
risk_notes: "性能値と比較結果はREADMEに掲載された作者側の報告で、独立検証は確認していない。READMEが示す evidence ファイルの内容や、実行に必要なハードウェア条件もこの資料からは確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/toyxyz3/status/2125516099131457711"]
fetched_at: "2026-12-28T17:48:17.755092+00:00"
---

# ComfyUI-Qwen3.5-H3

## 出来ること

- READMEによると、Qwen/Qwen3.5-9Bの中間層表現を取り出し、学習済みの4096→5120射影と任意のLoRAを適用して、MiniMax-H3 Ref2VA向けのComfyUI CONDITIONINGを出力する。静止画参照とテキストを使う構成として説明されている。

## 目的・背景

- Qwen3.5-9Bの表現をMiniMax-H3の入力形式に合わせ、MiniMax-H3のQwen3-VL-32B teacherに対して共同学習した射影とLoRAを利用する構成。性能改善に関する数値はREADME記載の作者側の報告で、独立検証済みの結果ではない。

## 依存関係

- READMEの手順ではComfyUI、Qwen3.5-9Bのテキストエンコーダーファイル、リポジトリのrequirements.txtを使用する。LoRAと射影の重みはauto_downloadを有効にするとHugging FaceのAlissonerdx/Qwen3.5-9B-Minimax-H3から取得すると記載されている。依存パッケージの内訳は添付READMEでは確認できない。

## 実行条件

- ComfyUIのcustom_nodes配下にリポジトリを配置し、requirements.txtをインストールしてComfyUIを再起動する手順が記載されている。Qwen3.5-9Bの指定ファイルをComfyUIのLoad CLIPで読み込み、Apply Qwen3.5-H3 Projection & LoRAへ接続する。OS、必要VRAMなどのハードウェア条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallation例に従ってComfyUI/custom_nodesへcloneし、requirements.txtをインストールして再起動する。Load CLIPでQwen3.5-9Bテキストエンコーダーを読み込み、出力をApply Qwen3.5-H3 Projection & LoRAへ接続する。use_loraとauto_downloadを有効にし、出力をMiniMax H3 Reference to Videoへ接続する。

## 変更履歴

- 2026-12-28: 初回登録

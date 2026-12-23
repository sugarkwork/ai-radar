---
name: "Fel's NPC Forge"
genre: "image-gen"
url: "https://github.com/Fel101/fels-npc-forge"
repo: "Fel101/fels-npc-forge"
license: "MIT"
stars: 2
forks: 0
open_issues: 0
size_kb: 19898
language: "Python"
created: "2026-11-20"
updated: "2026-12-14"
archived: false
commits_30d: 90
commits_90d: 91
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135752035572322370"]
fetched_at: "2026-12-23T18:46:14.817844+00:00"
---

# Fel's NPC Forge

## 出来ること

- READMEによると、キャラクター設定やプロフィールを作成し、ComfyUI上で動くモデルを使ってポートレート、表情、透過全身スプライト、歩行アニメーション、モデルシートなどを生成できます。Godot 4やRPG Maker MZ向けのピクセルゲーム用素材もまとめて出力できると説明されています。これらはREADMEの機能説明であり、ここで独立に動作確認した結果ではありません。

## 目的・背景

- 自分のPC上でゲーム用キャラクター素材を作るツールとして説明されています。キャラクター設定や会話データの作成にはGPUが不要で、画像・アニメーション・3Dモデルの生成にはComfyUIとGPUが必要とされています。

## 依存関係

- 画像生成にはComfyUI 0.36以降が必要とREADMEに記載されています。手動セットアップではPython 3.10以降を使用します。エクスポートや素材編集に使うツールの要件はREADMEからリンクされたRequirements文書に案内されています。

## 実行条件

- READMEの目安では、GPUなしでもキャラクター設定や会話パックを作成できます。画像生成の対応モデルと必要なGPUメモリは構成によって異なり、表では約8 GBから32 GBまでの区分が示されています。モデルファイルの容量や生成時間はREADME記載の条件に基づく説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではGitHubの最新リリースからセットアップファイルを取得して実行するか、itch.ioの配布ページを使う手順がREADMEにあります。手動の場合は公式リポジトリをcloneし、Windowsでは`setup.bat`、LinuxまたはmacOSでは`./setup.sh`を実行してから、`start.bat`または`python server.py --open`で起動します。キャラクターシートは「Roll NPC」から作成して「Save」で保存し、画像はシート上の「Add a portrait」から生成する手順です。画像生成時はComfyUIとモデルのセットアップが必要です。

## 変更履歴

- 2026-12-23: 初回登録

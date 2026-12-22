---
name: "LTX Desktop"
genre: "video-gen"
url: "https://github.com/Lightricks/LTX-Desktop"
flags: ["unverified"]
risk_notes: "ベータ版で破壊的変更の可能性がある。ローカル生成の可否はGPU・メモリ・OSに依存する。LTX 2.5の重みと一部LoRAにはHugging Faceのアクセス条件がある。"
repo: "Lightricks/LTX-Desktop"
stars: 2556
forks: 494
open_issues: 82
size_kb: 208638
language: "Python"
created: "2026-03-04"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 4
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2135271208329560497"]
fetched_at: "2026-12-22T13:24:12.973967+00:00"
---

# LTX Desktop

## 出来ること

- テキスト・画像・音声から動画を生成する。Retakeで指定区間を再生成し、Extendで前後にフレームを追加する。IC-LoRAによる映像効果、LoRAによるスタイルやカメラ移動の指定にも対応する。生成ジョブは共有キューで管理し、結果はAssetsに保存する。

## 目的・背景

- LTXモデルを使った動画生成をローカルのデスクトップ環境で行うためのオープンソースアプリ。標準のローカルモデルはLTX 2.5 Fast。LTX 2.3 Fastも選択できる。ProモデルはGen SpaceとVideo EditorでのAPI利用に限られる。任意のクラウド機能ではプロンプトやメディアが外部に送信される場合がある。

## 依存関係

- Windows・Linuxのローカル生成にはCUDA対応NVIDIA GPU、MacではApple Siliconが必要。LinuxにはNVIDIAドライバーが必要。初回設定でモデルをダウンロードする。ゲート付きモデルにはHugging Faceへのサインインが必要。AssistantはGemini APIキーまたは別途ダウンロードするローカルQwen 3.5 9Bを使用する。

## 実行条件

- Windows 10/11 x64はVRAM 24 GB以上（32 GB推奨）、RAM 64 GBを推奨。LinuxはUbuntu 22.04以降相当のx64/arm64でVRAM 24 GB以上（32 GB推奨）、RAM 32 GBを推奨。macOSのアプリ要件は14以降で、ローカル生成には26以降が必要。Apple Siliconでは全ローカルジョブに48 GB以上を推奨し、32 GBが公称最低推奨容量。全環境で空きディスク100 GB以上、LoRA追加時は160 GB以上になる場合がある。低スペック時は利用可能な機能が制限される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからOSに合うインストーラーを取得する。Windows x64はSetup.exe、Apple Silicon Macはarm64.dmg、Linuxは対応アーキテクチャのAppImageまたはdebを選ぶ。
2. インストールして起動する。
3. 初回Setupで必要に応じてHugging Faceにサインインし、モデルをダウンロードする。任意のAPI機能を使う場合はキーを設定する。
4. HomeからText to Videoなどを選び、入力を指定して生成する。結果はAssetsで確認する。

## 変更履歴

- 2026-12-22: 初回登録

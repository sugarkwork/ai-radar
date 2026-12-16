---
name: "ControlNet for Stable Diffusion WebUI"
genre: "image-gen"
url: "https://github.com/Mikubill/sd-webui-controlnet"
flags: ["unverified"]
risk_notes: "更新状況の測定値では最終更新日は2024-08-12、直近30日・90日のコミット数は各0件です。"
repo: "Mikubill/sd-webui-controlnet"
stars: 17770
forks: 1990
open_issues: 172
size_kb: 18436
language: "Python"
created: "2023-02-12"
updated: "2024-08-12"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:04:04.034892+00:00"
---

# ControlNet for Stable Diffusion WebUI

## 出来ること

- 公式READMEは、この拡張機能がAUTOMATIC1111のStable Diffusion web UIにControlNetを追加し、元のStable Diffusionモデルへの追加をオンザフライで行うため、モデルのマージは不要と説明しています。READMEには各種ControlNet/T2I Adapterモデル対応、Pixel-Perfectモード、参照画像を使うreference-onlyなどの機能も記載されています。これらはREADMEに記された作者側の説明です。

## 目的・背景

- AUTOMATIC1111のWeb UI上でControlNetなどの制御機能を利用する拡張機能です。

## 依存関係

- AUTOMATIC1111 Stable Diffusion web UIが必要です。モデルは別途ダウンロードし、READMEが案内するModel-download資料を参照します。

## 実行条件

- READMEはAUTOMATIC1111 Stable Diffusion web UIへの導入を案内しています。OSやハードウェア要件の記載は、確認したREADME抜粋からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Web UIの「Extensions」タブを開き、「Install from URL」を選ぶ。
2. リポジトリURL `https://github.com/Mikubill/sd-webui-controlnet.git` を入力してInstallを押す。
3. インストール後、「Installed」タブで「Check for updates」を実行し、「Apply and restart UI」を押す。
4. Web UIとターミナルを完全に再起動する。
5. ControlNetモデルをダウンロードして所定のフォルダに置き、必要ならModel欄の更新ボタンで一覧を更新する。

## 変更履歴

- 2026-12-16: 初回登録

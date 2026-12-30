---
name: "Photohuman"
genre: "3d-motion"
url: "https://github.com/super3/photohuman"
repo: "super3/photohuman"
license: "MIT"
stars: 124
language: "Python"
created: "2026-12-25"
updated: "2026-12-30"
forks: 24
open_issues: 33
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 413942
archived: false
flags: ["unverified"]
risk_notes: "READMEではGLBをBlender 4.5、Godot 4.3、three.jsで試したと記載。UnityとUnrealについては利用報告を募っており、対応状況はREADMEから確認できない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138122916323524901"]
fetched_at: "2026-12-30T13:10:27.031935+00:00"
---

# Photohuman

## 出来ること

- 顔写真をブラウザに読み込み、人物の顔や体形を合わせて、髪型、肌、目、アクセサリー、服、照明などを調整できます。まばたき、呼吸、視線、表情の動作があり、英語の台詞を入力すると音声と口の動きを表示します。画面上の人物を、24関節の骨格と52個のARKit顔形状を含むglTF 2.0形式のGLBとして保存できます。

## 目的・背景

- ブラウザ上で動く3D人物の作成・表示アプリです。READMEによると、写真の処理は端末上で行われ、写真はアップロードされません。写真から作った人物の似かたには限界があり、肌色、顎や首、髪型、アクセサリーなどで誤差が出る場合があると説明されています。

## 依存関係

- READMEには、WebGL2とJavaScript modulesを使い、フレームワーク、ビルド手順、サーバーアプリは不要とあります。写真フィッティングにはGoogleのGNM head model、音声には端末上で動くPhononモデルを使用すると記載されています。静止画テストにはNodeとPlaywrightが必要です。

## 実行条件

- フォルダを静的ファイルサーバーで配信し、WebGL2対応の現行ブラウザで開きます。READMEの例は `python3 -m http.server 8080` です。アプリ本体は約22 MBで、初回の写真処理、音声、似かた表示には追加データの読み込みが発生します。グラフィックスチップを強く推奨し、主にChromium系ブラウザで試したとのことです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのフォルダを静的ファイルサーバーで配信し、WebGL2対応ブラウザで開きます。アプリで「People → Add a photo」から顔写真を追加し、人物を調整します。GLB保存は「More → Save as 3D model」です。READMEでは、GLBは腕を下げた姿勢で、指の関節とアニメーションを含まず、服の下の皮膚もないと説明されています。

## 変更履歴

- 2026-12-30: 初回登録

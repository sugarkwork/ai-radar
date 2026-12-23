---
name: "NOIRADIX Studio"
genre: "other"
url: "https://github.com/dotlinux26/noiradix-studio"
license: "unknown"
flags: ["unverified"]
risk_notes: "投稿はプロンプトツールがPIX2の全コンテキストを含められると述べていますが、READMEで確認できるのは、任意のソースコンテキストを含むプロンプトをコピーして外部AIに渡す機能までです。全コンテキストの範囲や実用性は確認できていません。 GitHub APIでライセンスを確認できていません。"
repo: "dotlinux26/noiradix-studio"
stars: 19
forks: 7
open_issues: 0
size_kb: 9818
language: "JavaScript"
created: "2026-11-06"
updated: "2026-11-16"
archived: false
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122985665235186042"]
fetched_at: "2026-12-23T21:23:59.748222+00:00"
---

# NOIRADIX Studio

## 出来ること

- 公式READMEによると、ブラウザー上でスプライトシートのフレームを編集し、レイヤー、グループ、領域、パレット、対称描画を使えます。4方向・8方向・プラットフォーマー向けなどのアニメーションクリップをプレビューでき、PNG、TexturePackerデータ、Unity 2D Packageを書き出せます。PIX2を使うAI作業では、任意のソースコンテキストを含むプロンプトをコピーして外部アシスタントに渡せます。AI機能はアプリ内蔵ではありません。

## 目的・背景

- ピクセルアートと2Dゲーム用スプライトアニメーションを作成し、Unityへ取り込むためのエディターとしてREADMEで紹介されています。

## 依存関係

- READMEでは、アプリ自体にアカウントやサーバーへの依存はないと説明されています。Unity取り込みにはUnityプロジェクトと、書き出したPNG・`.pix2.json`メタデータ・`Pix2UnityImporter.cs`が必要です。

## 実行条件

- README記載の方法は、ホスト済みサイトを開くか、リポジトリを取得してローカル実行するものです。ローカル起動スクリプトとしてWindows用`start-noiradix-studio.bat`、Linux/macOS用`./start-noiradix-studio.sh`が記載されています。初回利用にはホスト済みサイトまたはローカルファイルへのアクセスが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開始手順では、noiradix.meを開いてNewまたはOpenを選び、フレームをダブルクリックして描画し、Previewでアニメーションを確認します。Unityでは、StudioからUnity 2D Packageを書き出し、PNGと`.pix2.json`をUnityプロジェクトへコピーして、`Pix2UnityImporter.cs`を`Editor/`フォルダーに置きます。メタデータを右クリックして「NOIRADIX → Import Spritesheet and Animations」を選ぶと、READMEの説明ではフレーム矩形に基づくスプライト資産と`.anim`クリップが作成されます。Animator Controllerとシーンの設定はUnity側で行います。

## 変更履歴

- 2026-12-23: 初回登録

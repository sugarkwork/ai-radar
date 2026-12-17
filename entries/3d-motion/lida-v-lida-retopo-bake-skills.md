---
name: "Lida Retopo & Bake"
genre: "3d-motion"
url: "https://github.com/Lida-V/lida-retopo-bake-Skills"
repo: "Lida-V/lida-retopo-bake-Skills"
license: "GPL-3.0"
stars: 6
language: "Python"
created: "2026-11-27"
updated: "2026-11-27"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1804
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べる「目の形状補正」の具体的な手順や機能はREADMEで確認できません。口周りの頂点補正は投稿上、新バージョンで実装予定とされています。README記載の動作確認は作者による記述であり、独立した実機検証ではありません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/LidaMidorin/status/2133176732576584111"]
fetched_at: "2026-12-17T08:20:22.165609+00:00"
---

# Lida Retopo & Bake

## 出来ること

- READMEによると、AI生成3Dキャラクターを対象に、BlenderアドオンまたはCLIでリトポロジー、UV展開、テクスチャベイクを行います。顔・目・口のリトポロジー、非顔部分の処理、部位別アトラス作成、監査レポートとプレビュー出力などが説明されています。顔形状そのものの補正と髪の100%クワッド再構築は対象外です。

## 目的・背景

- READMEは、AI生成モデルに見られる三角面中心のメッシュ、口や関節の構造、UVの細分化などを課題として挙げ、動かす・塗るためのメッシュとベイク済みテクスチャを作る目的を説明しています。これらはREADMEに記された作者の説明です。

## 依存関係

- README記載の実行条件はBlender 4.2以上です。Blender 5.3.0／Windowsで動作確認済みとの記述があります。その他の依存関係は添付READMEから確認できません。

## 実行条件

- README記載の条件はBlender 4.2以上。アドオンはZIPからBlenderのプリファレンスでインストールして有効化します。CLI例はBlenderのバックグラウンドモードで実行し、blenderコマンドがPATHにない場合は実行ファイルのパスに置き換えるよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのUI手順：BlenderにアドオンZIPをインストールして有効化し、3DビューポートのサイドバーでLida Retopoを開きます。元モデルを読み込んで診断し、顔リトポ、非顔リトポ、クリーンUV展開、ベイク、監査JSONとプレビュー出力の順に実行します。CLIではREADME記載のpipelineコマンドに入力モデル、出力先、レポート先、解像度などを指定して一括実行できます。

## 変更履歴

- 2026-12-17: 初回登録

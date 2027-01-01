---
name: "Ashen · Studio City"
genre: "3d-motion"
url: "https://github.com/embwl0x/ashen-engine"
repo: "embwl0x/ashen-engine"
license: "Apache-2.0"
stars: 43
language: "Python"
created: "2026-12-22"
updated: "2027-01-01"
forks: 11
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 146273
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/oimatrixioYT/status/2138272498718228634"]
fetched_at: "2027-01-01T12:37:21.220613+00:00"
---

# Ashen · Studio City

## 出来ること

- READMEでは、エージェントへの自然文指示からシーン構築、カメラ移動、音声追加、動画と編集可能なファイルの生成までを行うローカル実行型の映像制作エンジンと説明されている。コードで形状や街並みを作るほか、モデル・画像の取り込み、キャラクターの動き、複数ショット、音声合成などの項目が案内されている。Blender、Godot、Unity、Unrealとの連携ページもある。

## 目的・背景

- 映像を一文で指示し、エージェントが制作工程を進められる環境を提供することを掲げている。READMEには、Mac上でエージェントが制作した映像の抜粋と、Linux・Windows向け案内も掲載されている。映像の品質・生成結果に関する説明はREADME記載の作者説明であり、独立検証ではない。

## 依存関係

- エージェントには、コンピューター上でコマンドを実行しファイルを確認できる機能が必要とREADMEにある。Macアプリにはエンジンが含まれる。Linuxではセットアップ手順が用意され、グラフィックスカードなしでも動作するとの記述がある。Linuxで台詞を使う場合はeSpeak NGのインストールが案内されている。

## 実行条件

- README記載のMacアプリはApple Silicon搭載MacとmacOS 13以降が対象。Linux向けセットアップおよびWindows向けキットも案内されている。Cinema品質の機能は、レイトレーシングとハードウェアHEVCに対応するMacを条件として説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MacではDMGを取得し、AshenをApplicationsへ移して起動する。初回セットアップを行い、アプリを開いたまま、コマンド実行とファイル確認ができるエージェントにREADME記載の指示を渡す。アプリのLive表示で結果を確認し、必要なら画像を選んで修正指示を入力する。MacまたはLinuxのセットアップ後は、エンジンフォルダーから `./run.sh agent board metropolis` でシーンを作成し、`./run.sh agent render metropolis --soundtrack auto` でレンダリングする手順も記載されている。

## 変更履歴

- 2027-01-01: 初回登録

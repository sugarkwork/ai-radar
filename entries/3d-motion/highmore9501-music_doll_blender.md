---
name: "MusicDoll Blender"
genre: "3d-motion"
url: "https://github.com/highmore9501/music_doll_blender"
repo: "highmore9501/music_doll_blender"
license: "MIT"
language: "Python"
created: "2026-08-07"
updated: "2026-12-30"
forks: 1
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 62
size_kb: 14655
archived: false
flags: ["unverified"]
risk_notes: "投稿本文の「セーブ後に再読み込みして全ポーズを確認する」等の具体的な経緯・手順は、添付READMEだけでは確認できない。個別skillの内容と再現性は未確認。README記載の実行例・実測状況はリポジトリ作者の報告であり、独立した動作確認ではない。"
stars: 4
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/highmore9501/status/2138847696551383286"]
fetched_at: "2027-01-02T04:46:28.354698+00:00"
---

# MusicDoll Blender

## 出来ること

- Blender用の演奏アニメーションプラグイン。複数の演奏者と楽器を管理し、操作用コントローラーの作成、姿勢状態の保存・読み込み、演奏データの入出力、コントローラーや鍵盤へのキーフレーム生成を行う。READMEでは8種類の楽器に対応すると説明している。リポジトリには、骨格改造、楽器コントローラー設置、FBX書き出し、Unreal組み立て等を扱うエージェント用skillも含まれる。

## 目的・背景

- 楽器ごとに分かれていたプラグインの共通処理をまとめ、複数楽器・複数演奏者を同一のBlenderファイルで扱うためのフレームワークとして作成された。

## 依存関係

- READMEはBlender用プラグインとして説明し、Blender 5.0向けの配置例を示す。個別skillの追加依存関係はREADMEから確認できない。

## 実行条件

- READMEの手順は、`src/`を`music_doll_blender`へ改名してBlenderのアドオンディレクトリへ配置するか、zipとしてインストールし、設定画面から有効化するもの。skillの例では`blender -b --factory-startup -P`を使ったヘッドレス実行を示す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `src/`を`music_doll_blender`に改名してBlenderのアドオンディレクトリへ配置するか、`src/`をzip化してBlenderの設定画面からインストールする。2. MusicDoll Blenderを有効化する。3. 3DビューのサイドバーでMusicDollを開き、キャラクター、楽器、骨格、楽器オブジェクトを登録する。4. 対応楽器のパネルで「Setup Objects」を実行する。左手ポーズskillの具体的な操作は添付READMEに含まれていない。

## 変更履歴

- 2027-01-02: 初回登録

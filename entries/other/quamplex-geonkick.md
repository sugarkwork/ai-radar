---
name: "Geonkick"
genre: "other"
url: "https://github.com/quamplex/geonkick"
repo: "quamplex/geonkick"
license: "GPL-3.0"
stars: 208
language: "C++"
created: "2023-09-21"
updated: "2026-12-20"
forks: 15
open_issues: 17
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 78
size_kb: 69524
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・実行条件・手順は公式リポジトリの説明に基づき、実機での動作や実用性は未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:13:36.211834+00:00"
---

# Geonkick

## 出来ること

- パーカッション音源を合成するソフトウェア音源です。キック、スネア、クラップ、ハイハット、シェイカーなどを生成できるとREADMEは説明しています。16楽器のキット、3レイヤー、レイヤーごとの3オシレーター、FM合成、エンベロープやフィルターを備え、JSON形式のプリセット・キットの読み書き、WAV・FLAC・Ogg・SFZへの書き出しに対応すると記載されています。GNU/Linuxではスタンドアロン、LV2、VST3、WindowsではLV2とVST3を利用できます。これらはREADMEに記載された機能で、実機での確認はしていません。

## 目的・背景

- パーカッション音を生成し、キットやプリセットを編集・書き出すためのフリーソフトウェア音源として説明されています。

## 依存関係

- ビルドにはlibsndfile、RapidJSON、JACK Audio Connection Kit、LV2開発ライブラリが必要とREADMEにあります。Debian系での例として、build-essential、cmake、libjack-dev、libsndfile-dev、rapidjson-dev、lv2-dev、libcairo2-devのインストールが示されています。VST3プラグインをビルドする場合はVST3 SDKも必要です。

## 実行条件

- スタンドアロン版はGNU/Linuxと起動中のJACKサーバーが必要です。プラグイン版はGNU/LinuxまたはWindowsと、LV2またはVST3対応ホストが必要とREADMEに記載されています。ビルド対象OSはGNU/LinuxとWindows（MSYS2/UCRT64を使用）です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのビルド手順は、ソースを取得してビルド用ディレクトリを作成し、`cd geonkick/build`、`cmake ../`、`make`、`make install`を実行するものです。VST3プラグインを含める場合は、VST3 SDKを用意し、`cmake -DVST3_SDK_PATH=<full system path to VST3 SDK folder> ../`を実行してから`make`、`make install`します。READMEにはDebian系向けの依存パッケージ導入例もあります。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "House Control for Android"
genre: "other"
url: "https://github.com/0xProbabillity/house-control-android"
repo: "0xProbabillity/house-control-android"
license: "MIT"
stars: 163
language: "Kotlin"
created: "2026-10-22"
updated: "2026-12-16"
forks: 16
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 8830
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130142830827811035"]
fetched_at: "2027-01-02T03:40:48.696193+00:00"
---

# House Control for Android

## 出来ること

- Androidスマートフォン／タブレットで、3Dフロアプラン上の照明をタップして切替、タイルをドラッグして調光し、長押しで明るさ・白色温度・色を調整できる。エアコンの電源、設定温度、モード、風量、スイング、睡眠・エコ設定を操作し、シーンで照明とエアコンをまとめて設定する。部屋や家具を描き、照明・エアコンを配置して実機にリンクするエディターも備える。Smart Life／Tuya、Home Assistant、Philips Hueを同じホームで利用でき、ハードウェア接続前はデモホームとシミュレーション機器で試せる。これらは公式READMEの説明であり、ここでは実機での動作を独立検証していない。

## 目的・背景

- 公式READMEは、Android端末上のライブ3Dモデルから照明、エアコン、シーンを操作するアプリとして説明している。Mac/iPhone版と同じフロアプランおよびレンダラーを使うとの記述もある。

## 依存関係

- 公式READMEに記載された接続先はSmart Life／Tuya、Home Assistant、Philips Hue。Home Assistantはネットワーク上のサーバーAPIと長期アクセストークン、HueはローカルブリッジAPI（CLIP v2）を使用する。WebViewはAndroid System WebViewまたはChrome 100以降が必要。

## 実行条件

- Android 8.0（API 26）以降のスマートフォンまたはタブレット、WebViewまたはChrome 100以降、OpenGL ES 3.0が必要。APKを端末に入れるか、ADBでインストールする手順がREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからAPKを取得し、Android端末で開いてインストールする。初回はブラウザーまたはファイル管理アプリからのアプリインストール許可が必要。起動後はデモホームが表示される。自宅のフロアプランはSettingsから新規作成し、Devicesで照明・エアコンを接続済みプラットフォームのデバイスにリンクする。Smart Lifeはアプリで読み取るサインインQRコード、Home Assistantは長期アクセストークン、Hueはブリッジのボタン操作で接続する。

## 変更履歴

- 2027-01-02: 初回登録

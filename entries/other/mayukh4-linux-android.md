---
name: "Linux on Android: GPU-Accelerated Desktop and Home Assistant, No Root"
genre: "other"
url: "https://github.com/mayukh4/linux-android"
repo: "mayukh4/linux-android"
license: "MIT"
stars: 4149
language: "Shell"
created: "2026-03-01"
updated: "2026-12-09"
forks: 310
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 7771
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2133206260895879528"]
fetched_at: "2026-12-25T19:48:40.602199+00:00"
---

# Linux on Android: GPU-Accelerated Desktop and Home Assistant, No Root

## 出来ること

- Termux上でAndroid端末にLinuxデスクトップ（XFCE4、LXQt、MATE、KDE Plasma）をセットアップし、Firefox、VLC、SSHなどを利用できます。READMEはSnapdragonのAdreno GPUでTurnipとZinkによるハードウェア加速を説明しています。別スクリプトでHome Assistant Coreを動かす構成も案内されています。

## 目的・背景

- 古いAndroid端末をLinuxデスクトップまたはHome Assistantサーバーとして使うためのシェルスクリプト群です。READMEによると、通常のデスクトップ環境はTermuxのネイティブパッケージとTermux-X11を使い、Home Assistantはglibc Pythonが必要なためprootのUbuntu環境を使います。

## 依存関係

- README記載の導入アプリはTermux（F-DroidまたはGitHub Releases版）とTermux-X11です。デスクトップの導入では選択したデスクトップ環境に加え、Mesa、Zink、D-Bus、PulseAudioなどをセットアップします。

## 実行条件

- READMEはarm64（64-bit）、Android 7以降、空き容量5〜10 GBを目安として挙げ、RAMは3 GB以上（KDE Plasmaは4 GB以上）を推奨しています。Adreno以外のGPUも利用可能とされますが、ソフトウェアレンダリングになるとの説明です。端末別の記載ではOnePlus 5T、OnePlus 7 Pro、Samsung Galaxy S25でデスクトップ、Galaxy Tab A8でHome Assistant + HACSを使用したとされています（README上の作者記載）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. F-Droid版TermuxとTermux-X11をインストールします。2. Termuxで`termux-wake-lock; pkg upgrade -y`を実行します。3. デスクトップは`curl -fsSL https://raw.githubusercontent.com/mayukh4/linux-android/main/termux-linux-setup.sh | bash`を実行して選択肢に回答します。起動は`bash ~/start-linux.sh`の後にTermux-X11アプリを開きます。Home AssistantはREADME記載の`setup-homeassistant.sh`を使い、`bash ~/start-homeassistant.sh`の後に`http://<phone-ip>:8123`へアクセスします。READMEはスクリプトを実行する前に取得して読む方法も掲載しています。

## 変更履歴

- 2026-12-25: 初回登録

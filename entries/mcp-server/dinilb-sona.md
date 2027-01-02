---
name: "Sona"
genre: "mcp-server"
url: "https://github.com/dinilb/sona"
repo: "dinilb/sona"
license: "MIT"
stars: 4
language: "Swift"
created: "2026-11-09"
updated: "2026-11-11"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 47
size_kb: 7910
archived: false
flags: ["unverified"]
risk_notes: "READMEは英語のみと明記しています。投稿の「iPhoneとApple Watch対応」はiOS用コンパニオンアプリの記載と整合しますが、その各アプリの機能範囲は添付README本文だけでは確認できません。README記載の速度・精度・資源使用量は作者によるM2 MacBook Air上の測定値で、独立実測ではありません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130148145543962814"]
fetched_at: "2027-01-02T04:02:57.065830+00:00"
---

# Sona

## 出来ること

- Macのマイク音声をリアルタイムで文字起こしし、話者ごとに表示します。任意でMacの再生音声も別トラックとして文字起こしできます。キーを押して話した内容を入力中のアプリへ貼り付ける音声入力、会話をMarkdownノートとして保存する機能、Claude・Cursor・CodexなどのMCPクライアントからノートやライブ文字起こしを読む機能もREADMEに記載されています。

## 目的・背景

- 会話をMac上で記録し、必要に応じてAIエージェントから参照できるようにする音声アシスタントです。READMEでは、アカウント・クラウド・APIキー・分析機能を使わず、音声モデルを一度ダウンロードすると処理はMac上で行うと説明されています。

## 依存関係

- ビルドにはXcode 26が必要です。音声モデルは初回にダウンロードします。README記載ではライブ文字起こしと音声入力用に約960 MB、常時ノート機能を有効にする場合はさらに約465 MBです。

## 実行条件

- Apple Silicon搭載Mac、macOS 14以降が対象で、READMEではmacOS 27でテスト済みとされています。マイク利用にはMicrophone権限が必要です。音声入力にはAccessibility権限が必要で、Mac再生音声の取得にはmacOS 14.2以降とSystem Audio Recording権限が必要です。英語のみ。iPhoneとApple Watch向けコンパニオンアプリがios/にあるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesにDMGがある場合はダウンロードして開き、SonaをApplicationsへドラッグします。DMGがない場合は、Xcode 26を用意し、リポジトリをcloneしてディレクトリに移動後、`make install`を実行します。初回起動時に録音方法を選び、必要な権限を許可して音声モデルをダウンロードします。

## 変更履歴

- 2027-01-02: 初回登録

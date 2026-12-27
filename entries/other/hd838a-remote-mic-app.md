---
name: "无线麦 SayAll"
genre: "other"
url: "https://github.com/HD838A/remote-mic-app"
repo: "HD838A/remote-mic-app"
license: "GPL-3.0"
stars: 3406
language: "Swift"
created: "2026-07-22"
updated: "2026-12-26"
forks: 387
open_issues: 228
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 427655
archived: false
flags: ["unverified"]
risk_notes: "README本文の取得範囲が「使用语音输入」節の途中までのため、同節の後半手順は未確認。投稿者が挙げた豆包输入法、Typeless、Raycastとの個別互換性や動作は、取得済みREADME本文では確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2124501150699606481"]
fetched_at: "2026-12-27T02:40:23.539766+00:00"
---

# 无线麦 SayAll

## 出来ること

- READMEによると、无线麦 SayAllは対応するBluetooth音声リモコンをMacの無線マイクとして使うmacOSアプリ。音声入力はボタンを押して話し、離して停止する方式で、音声を仮想マイクへ送り、別途インストールした音声入力ツールで文字にする。アプリはMacの既定の入力・出力デバイスを自動変更しない。READMEにはキー操作や複合アクションなどの機能説明もあるが、一部は「真实环境验证中（実環境で検証中）」と記載されている。投稿者は豆包输入法、Typeless、Raycast内蔵の音声入力で使えたと報告しているが、これは投稿者の報告であり、README本文で個別検証を確認したものではない。

## 目的・背景

- READMEは、Bluetooth音声リモコンから音声入力を手軽に行い、Mac上の操作と結びつけるアプリとして説明している。投稿者はテレビ用リモコンをMacの音声入力に使った体験を紹介している。

## 依存関係

- README記載の利用要件は、Apple Silicon MacではmacOS 14以降、Intel MacではmacOS 13以降、および小米蓝牙遥控器 2（RC001）または2 Pro（RC003）。音声入力には、インストーラー同梱の互換マイク、または既存のBlackHole 2ch等のループバック音声デバイスが必要で、別途音声入力ツールをインストールする。

## 実行条件

- READMEは対応OSをApple Silicon MacのmacOS 14以降、Intel MacのmacOS 13以降と記載。初回利用ではBluetoothの有効化、リモコンのペアリング、アプリのBluetooth・入力監視・アクセシビリティ権限の許可を案内している。権限許可後はアプリを完全終了して再起動する手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの初回手順に沿い、Macのシステム設定でBluetoothを有効にする。リモコンの「ホーム」と「メニュー」を同時に長押ししてペアリング状態にし、Macで対応するリモコン名のデバイスを接続する。SayAll.appを起動し、Bluetooth・入力監視・アクセシビリティ権限を許可してアプリを再起動する。音声入力時は互換仮想マイクを選び、利用する音声入力ツール側でも同じデバイスを選ぶ。README本文の取得範囲では「使用语音输入」節の後半が未取得のため、その先の詳細な設定手順は確認できていない。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "MicYou for iOS"
genre: "other"
url: "https://github.com/MicYou-Dev/MicYou-iOS"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEの機能欄はUSBケーブル接続を案内している一方、既知の制限欄はUSB接続モード非対応としている。USB対応状況は資料内で確定できない。 README内でUSB接続の説明が食い違っています。「機能」欄ではUSB接続を案内していますが、「既知の制限」欄ではUSB接続モード非対応としています。USB対応状況は確定できません。"
repo: "MicYou-Dev/MicYou-iOS"
stars: 89
forks: 11
open_issues: 2
size_kb: 8118
language: "Swift"
created: "2026-04-19"
updated: "2026-12-31"
archived: false
license: "GPL-3.0"
commits_30d: 9
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/fhwofjow51260/status/2125933212841214402"]
fetched_at: "2026-12-31T13:24:31.117483+00:00"
---

# MicYou for iOS

## 出来ること

- READMEによると、iPhoneまたはiPadのマイク音声を局域網経由でPCへ送るiOSクライアントです。BonjourによるPC検索、手動IP接続、Opusまたは16-bit PCM、サンプルレートやチャンネルの選択、入力ゲイン調整、ロック画面・バックグラウンドでの継続転送に対応すると説明されています。USB接続の記述はREADME内で矛盾しています。

## 目的・背景

- READMEでは、iPhoneまたはiPadをPC用マイクとして使うアプリと説明されています。利用には別途MicYouデスクトップ版が必要です。

## 依存関係

- READMEは、デスクトップ版MicYou 2.xとの併用を案内しています。音声処理にはAVAudioEngineとAVAudioConverter、ネットワークにはNetwork.frameworkを使用すると記載されています。

## 実行条件

- README記載の要件はiOS 17.0以上です。接続開始時にマイクとローカルネットワークの権限が必要です。READMEは、iOSの制約により録音開始はアプリが前面にある間に行い、転送開始後はロックまたはバックグラウンド移行が可能と説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1. PCでMicYouデスクトップ版を起動し、Wi-Fiモードを選ぶ。2. iPhoneまたはiPadを同じLANに接続し、アプリでPCを選択する。見つからない場合はPCのIPアドレスを手入力する。3. マイクとローカルネットワークの権限を許可して「接続」を押す。4. PC側の音声・ゲーム・配信・録音ソフトで、MicYouが設定した仮想マイクを入力デバイスに選ぶ。

## 変更履歴

- 2026-12-31: 初回登録

---
name: "UpdateLock"
genre: "other"
url: "https://github.com/hhht110/UpdateLock"
flags: ["unverified"]
risk_notes: "READMEによると、今回のリリースではWindows 7、Windows 11、Windows Server 2016で禁止・再起動・復元の全手順を実機検証していない。作者はWindows 10の実行画面を確認したと記載している。重要データをバックアップし、更新のインストール・削除中は操作しないこと。v3.3 EXEは信頼されたAuthenticode証明書で署名されておらず、Windowsで未知の発行元やSmartScreenの警告が表示される場合がある。 GitHub APIでライセンスを確認できていません。"
repo: "hhht110/UpdateLock"
stars: 259
forks: 23
open_issues: 0
size_kb: 297
language: "C++"
created: "2026-08-15"
updated: "2026-10-11"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2122435288085721537"]
fetched_at: "2026-12-22T08:15:40.488720+00:00"
---

# UpdateLock

## 出来ること

- 公式READMEによると、Windows 7/10/11およびWindows Server 2016向けのネイティブWin32 x86ツール。OSに応じたポリシーや設定を変更してWindows Updateの自動更新を抑制し、保存した元の状態を使って復元する機能を備える。Windows 10では自動更新制御とは別に、Windows 11へのアップグレードを禁止・復元する機能も説明されている。READMEは状態表示について「所检查策略达到目标值，不代表所有后台更新通道永久停止」と明記しており、すべての更新経路が恒久的に止まることを示すものではない。

## 目的・背景

- Windows Updateの自動更新や再起動を制御し、必要なときに元の状態へ戻せるようにするツールとしてREADMEに説明されている。Windows 10/11では更新サービス自体を停止せず、ポリシーを変更する方式。Windows 7ではREADME記載の対象にwuauservの停止・無効化を含む。

## 依存関係

- README記載ではネイティブC++/Win32の単一ファイルツールで、.NETや追加ランタイムへの依存はない。ビルドにはVisual Studio Build Tools、MSVC v141ツールチェーン、Windows 10 SDK 19041が必要。

## 実行条件

- READMEではWindows 7 SP1、Windows 10、Windows 11、Windows Server 2016での実行を記載し、UAC管理者権限を要求するとしている。Server 2016は実バージョン10.0 / Build 14393 / Serverの場合に限って有効化し、未検証の他のWindows Serverバージョンは自動許可しない。Windows 10からWindows 11へのアップグレードロックはWindows 10のみで利用可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 作者はGitHub Releasesから単一EXEを取得し、Release掲載のSHA-256でファイル整合性を確認するよう案内している。管理者権限で起動し、対象OSで利用可能な更新制御またはWindows 10のアップグレードロック機能を選ぶ。復元操作では保存された元の状態を戻す。Windows Updateが更新をインストールまたは削除している最中には操作しない。OS別の実機検証範囲はREADMEの注意を確認する。

## 変更履歴

- 2026-12-22: 初回登録

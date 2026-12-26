---
name: "3DPrint-Filament-RFID-Tool"
genre: "other"
url: "https://github.com/m0h31h31/3DPrint-Filament-RFID-Tool"
repo: "m0h31h31/3DPrint-Filament-RFID-Tool"
license: "unknown"
stars: 268
language: "Kotlin"
created: "2026-01-16"
updated: "2026-12-20"
forks: 30
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 5
size_kb: 6609
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはREADMEおよび提供されたリポジトリ情報から確認できません。利用条件は不明です。Mifare Classicの読み書き対応は端末のハードウェアに依存し、一部のPixelやSamsung端末では完全な読み書きができない場合があるとREADMEに記載されています。機能の実機動作は独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2133122764735394263"]
fetched_at: "2026-12-26T03:47:34.461580+00:00"
---

# 3DPrint-Filament-RFID-Tool

## 出来ること

- READMEでは、Bambu Lab、Creality、SnapmakerのフィラメントRFIDタグの読み取りと書き込み・複製に対応すると説明されています。Bambu Labはタグ情報の読み取り、スプールごとの残量管理、タグデータの共有ライブラリ、バックアップ・復元などを掲載。Crealityはタグ情報の読み取りと設定で有効にする書き込み、Snapmakerはタグ情報の読み取りと共有ライブラリを掲載しています。

## 目的・背景

- フィラメントのRFIDタグをAndroidスマートフォンで扱い、タグ情報やスプール在庫を管理することを目的とするアプリとしてREADMEに紹介されています。追加ハードウェア不要と説明されています。

## 依存関係

- READMEに記載された利用条件は、NFCおよびMifare Classicの読み書きに対応したAndroid端末です。端末によっては検出のみで完全な読み書きができない場合があるとされています。

## 実行条件

- Android 9.0以上。NFCとMifare Classicの読み書き対応が必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の配布先はGitHub ReleasesとGitee Releasesです。対応するAndroid端末にアプリを導入し、アプリの読み取り画面でブランドを選択してタグを読み取ります。Crealityタグへの書き込みは設定で有効にする必要があるとREADMEに記載されています。

## 変更履歴

- 2026-12-26: 初回登録

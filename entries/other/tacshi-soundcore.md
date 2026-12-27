---
name: "Soundcore Manager（安克录音豆）"
genre: "other"
url: "https://github.com/tacshi/Soundcore"
repo: "tacshi/Soundcore"
license: "MIT"
stars: 385
language: "Dart"
created: "2026-07-12"
updated: "2026-12-24"
forks: 106
open_issues: 4
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 11
size_kb: 2269
archived: false
flags: ["unverified"]
risk_notes: "READMEは、新ファームウェア03.56/03.66以降のBLE認証変更について、単体テスト済みだが実機でのエンドツーエンド確認は未実施と明記。Apple端末処理はiOS 26以降で、端末と言語に依存する。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2124944320444911810"]
fetched_at: "2026-12-27T16:59:03.533421+00:00"
---

# Soundcore Manager（安克录音豆）

## 出来ること

- soundcore Work（安克 AI 录音豆 / D3200）向けのローカル管理アプリ。READMEによると、BLEでのペアリング・接続、録音の閲覧と制御、Apple端末処理またはSonioxによるリアルタイム／保存後の文字起こし、翻訳、Wi‑Fi SoftAP経由の録音一括エクスポートに対応する。Apple端末処理はiOS 26以降で、端末と言語に依存。Sonioxは任意でAPIキーが必要。

## 目的・背景

- 逆解析した機器プロトコル（PROTOCOL.md参照）を使い、飛書アプリから独立してD3200を管理するFlutterアプリとして説明されている。

## 依存関係

- Flutter製。文字起こしにApple端末処理または任意のSonioxを利用。READMEには、SonioxのAPIキー設定方法として環境変数SONIOX_API_KEYまたはアプリ設定画面が記載されている。

## 実行条件

- README記載の対応プラットフォームはAndroid、iOS、macOS（macOSはBluetooth entitlementが必要）。Flutter環境が必要。実行例はmacOSで`./scripts/debug-mac.sh`、iOSで`flutter run -d ios`、Androidで`flutter run -d android`。旧版AndroidではBLEスキャンに位置情報権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Flutter環境を用意し、リポジトリを取得して依存関係を解決したうえで、README記載の対象プラットフォーム向けコマンドを実行する。macOSは`./scripts/debug-mac.sh`、iOSは`flutter run -d ios`、Androidは`flutter run -d android`。iPhoneの操作ボタン連携は、録音豆に一度接続後、「設定 → 操作ボタン → ショートカット」で「安克录音豆 → Start Recording」を選ぶ。

## 変更履歴

- 2026-12-27: 初回登録

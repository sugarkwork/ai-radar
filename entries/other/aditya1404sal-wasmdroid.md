---
name: "wasmdroid"
genre: "other"
url: "https://github.com/Aditya1404Sal/wasmdroid"
repo: "Aditya1404Sal/wasmdroid"
license: "MIT"
stars: 2525
language: "Go"
created: "2026-12-06"
updated: "2026-12-25"
forks: 289
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6320
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2132924906807734515"]
fetched_at: "2026-12-26T08:37:52.626043+00:00"
---

# wasmdroid

## 出来ること

- Android 15・16・17をブラウザーのタブ内で起動し、APKやアプリバンドルをインストールして利用できる。READMEでは、アプリのクラッシュ表示やログ確認、ユーザー自身のリレーを介したadb・Android Studio接続、MCP経由のAIエージェントによる端末操作も案内されている。

## 目的・背景

- アプリのテスト用Android環境をブラウザーで利用し、必要に応じてAIエージェントにも端末操作を許可する用途としてREADMEが説明している。

## 依存関係

- ブラウザーで利用する。adb接続にはユーザー自身のコンピューターでリレーを起動する手順が記載されている。AIエージェント連携では、エージェント側のコンピューターにセットアップスクリプトを実行する手順がある。

## 実行条件

- README記載のクイックスタートではwasmdroid.devを開き、Android 15・16・17から選んで起動する。adb利用時はリレーを起動して端末側のAllow adbを有効にし、`adb connect 127.0.0.1:15555`を実行する。AIエージェント連携はセットアップ後、端末側で利用を有効にし、表示されたリンクをエージェントに渡して接続を承認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーでwasmdroid.devを開き、Android 15・16・17のいずれかを選んでStartを押す。APKは端末画面にドロップするかファイル選択でインストールする。adbやAIエージェント連携はREADMEの各セットアップ手順に従う。

## 変更履歴

- 2026-12-26: 初回登録

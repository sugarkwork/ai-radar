---
name: "PiPixiv"
genre: "other"
url: "https://github.com/darriousliu/PiPixiv"
repo: "darriousliu/PiPixiv"
license: "Apache-2.0"
stars: 373
language: "Kotlin"
created: "2023-06-20"
updated: "2026-12-28"
forks: 16
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35787
archived: false
flags: ["unverified"]
risk_notes: "対応プラットフォーム別の必要条件はREADME記載の範囲。AI翻訳の利用料金や各外部APIのアカウント・キー条件、翻訳品質はREADMEから確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2137429841024627077"]
fetched_at: "2026-12-28T15:33:30.786085+00:00"
---

# PiPixiv

## 出来ること

- 公式READMEは、Pixivのイラスト・漫画・UGOIRAの閲覧、ランキングやフォロー動向の確認、原画像・複数画像の一括ダウンロード、小説閲覧とTXT出力、複数アカウント管理、ネットワーク設定を機能として記載。OpenAI、Claude、Geminiおよび互換インターフェースを使った小説翻訳も記載されている。翻訳の料金、API利用条件、品質はREADMEで確認できない。

## 目的・背景

- READMEではPiPixivをCompose Multiplatform製のオープンソースPixivサードパーティークライアントと説明している。共有コードをAndroid、iOS、JVMデスクトップ向けに構成する。

## 依存関係

- READMEに記載された技術基盤はKotlin MultiplatformとCompose Multiplatform。AI翻訳はOpenAI、Claude、Geminiおよび互換インターフェースを利用可能とされる。個々の翻訳APIの料金・キー要件はREADMEに記載がない。

## 実行条件

- README記載の配布対象と最低条件：Android 8.0以降、iOS 18以降、Windows 10以降（x86_64）、macOS 12以降（Apple Silicon arm64）、LinuxはUbuntu 22.04／Debian 12以降または同時期のディストリビューション（x86_64）。配布形式は順にAPK、未署名IPA、MSI、DMG、AppImageまたはdeb。

対応言語: UIはREADME記載で13言語に対応。小説翻訳機能はOpenAI、Claude、Geminiおよび互換APIを利用可能とされるが、翻訳可能な入力・出力言語はREADMEの提示範囲では特定されていない。（出典: https://github.com/darriousliu/PiPixiv）
日本語対応: UIの日本語対応はREADME上で確認できる（日本語版READMEへのリンクあり）。AI小説翻訳で日本語を入力し中国語を出力できるかは、このREADME記載だけでは確認できない。（出典: https://github.com/darriousliu/PiPixiv）

## 最短手順

- READMEの「ダウンロード」から利用OS向けのGitHub Releaseを選び、同README記載のOS条件に合う配布物を入手する。AI翻訳を使う場合は設定で対応APIまたは互換サービスを構成する。READMEはAPI料金や認証条件を特定していない。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Android Ad Cleaner（肉呆去广告）"
genre: "other"
url: "https://github.com/rddmwmddr/android-ad-cleaner"
flags: ["unverified"]
risk_notes: "READMEの機種一覧は入力内で途中までの抜粋で、全対応範囲は確認できていない。機種・システム版ごとの動作や作者の効果説明は独立検証していない。純血鸿蒙への接続経路はREADME自身が実機未再確認と記載。"
repo: "rddmwmddr/android-ad-cleaner"
stars: 9989
forks: 825
open_issues: 276
size_kb: 30180
language: "Python"
created: "2026-10-24"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131260942826569848"]
fetched_at: "2026-12-27T20:26:33.331379+00:00"
---

# Android Ad Cleaner（肉呆去广告）

## 出来ること

- 公式READMEによると、国产安卓手机のシステム広告、热搜・资讯推荐、推广位、营销通知などを、システムやアプリ内の設定変更で処理する。広告コンポーネントは `pm suspend` で挂起し、机主の同意が必要。READMEは検索、负一屏カード、アプリストアのインストール・更新、天気警報、宅配通知などを保つとしている。

## 目的・背景

- 機種やシステム版によって設定画面が異なるため、機種別スクリプトやチェックリストで広告・推薦・通知の設定をまとめて変更するプロジェクト。READMEにはデスクトップクライアント、Androidアプリ、手動手順、AIエージェントやチャットAIを使う方法が案内されている。

## 依存関係

- デスクトップクライアント利用では、READMEの案内上、対応するMacまたはWindows PCとデータケーブルを用意し、スマートフォンで開発者モードとUSBデバッグを有効にする。Androidアプリ版はAndroid 11以上が対象と記載。個別の依存パッケージ一覧は添付READMEに記載なし。

## 実行条件

- READMEにはMac（Apple SiliconはM1以降、IntelはmacOS 11以上）、Windows 10/11向けデスクトップ版と、Android 11以上向けアプリ版が記載されている。基本のPC接続手順ではUSBデバッグを使う。作者はroot、ブートローダー解除、フラッシュを不要と説明している。機種別の対応状況はREADMEの表に記載があるが、入力された表は途中で切れている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのデスクトップ版案内では、対応OS用クライアントを入手し、スマートフォンで開発者モードとUSBデバッグを有効にしてPCへ接続する。クライアントで機種・システムを検出し、変更対象を選んで実行する。広告コンポーネントの挂起は机主の同意が必要。READMEは変更前の確認、進捗ログ、処理結果表示も説明している。

## 変更履歴

- 2026-12-27: 初回登録

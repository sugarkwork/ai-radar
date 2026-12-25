---
name: "PXPlay / PSPlay"
genre: "other"
url: "https://github.com/streamingdv/PSPlay-Application-Hosting"
flags: ["unverified"]
risk_notes: "アプリの個人利用ライセンスは有料。リポジトリ全体のソースコードライセンスはREADMEから確認できない。性能最適化の効果は作者の説明に基づく。 GitHub APIでライセンスを確認できていません。"
repo: "streamingdv/PSPlay-Application-Hosting"
stars: 473
forks: 17
open_issues: 0
size_kb: 214
language: "unknown"
created: "2024-04-29"
updated: "2026-11-18"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Av1dlive/status/2123505762823741571"]
fetched_at: "2026-12-25T05:02:32.837931+00:00"
---

# PXPlay / PSPlay

## 出来ること

- PlayStation向けのサードパーティー製Remote Playクライアント。作者によるとUSB・Bluetoothコントローラー、ビットレート調整、基本的なキーボード操作、複数コンソール登録、フルスクリーン表示に対応。Vulkanによる画像強調を伴うゼロコピー描画も説明されている。

## 目的・背景

- PXPlay（旧PSPlay、iOS版はMirrorPlayとして掲載）のアプリ配布用リポジトリ。ランチャーやフロントエンド向けの連携資料も案内されている。Sonyによる認定・推奨はない。

## 依存関係

- 開発に利用したオープンソースライブラリとしてJavaCV、libplacebo、OpenGLFX、LWJGL3、FFmpegを記載。PC版の一部としてlibplacebo JNIとSDL2経由のJamepad関連実装を公開している。Android単独APKはGoogle Playへの依存がないと説明されている。

## 実行条件

- README記載の対応環境はAndroid、iOS、Apple TV、Windows 10/11、Linux x64、IntelおよびApple Silicon Mac。PC完全版とAndroid単独APKには有効なライセンスが必要。PCライセンスはWindowsとLinuxで共用でき、Androidなど他のプラットフォームには別キーが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PC版はGitHub Releasesから対象環境の配布物を取得する。PC完全版またはAndroid単独APKを使う場合は公式ストアで対応ライセンスを購入する。AndroidはGoogle PlayまたはReleases、iOS・Apple TVはApp Storeから取得できる。外部ランチャー連携はREADMEが案内するTHIRD_PARTY_LAUNCHER_API.mdを参照する。

## 変更履歴

- 2026-12-25: 初回登録

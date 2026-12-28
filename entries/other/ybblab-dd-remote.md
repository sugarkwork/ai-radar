---
name: "DD-Remote"
genre: "other"
url: "https://github.com/ybblab/DD-Remote"
repo: "ybblab/DD-Remote"
license: "Apache-2.0"
stars: 673
language: "Kotlin"
created: "2026-11-25"
updated: "2026-12-25"
forks: 88
open_issues: 6
commits_30d: 23
commit_cadence: "daily"
commits_90d: 23
size_kb: 6267
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・接続方式・セキュリティ説明は作者による説明で、独立した動作検証は未実施。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2130604637954674735"]
fetched_at: "2026-12-28T15:50:13.878348+00:00"
---

# DD-Remote

## 出来ること

- Android 13以降のスマートフォンを被制御端末として、macOS、Windows、Linux、Android、iOS/iPadOSのControllerから操作する。READMEによると、アプリは独立した仮想画面で動き、許可したアプリだけを遠隔利用できる。接続は同一Wi‑Fiでの直接接続、遠隔でのWebRTC P2P、暗号化中継を経由する経路を案内している。

## 目的・背景

- Android端末内のアプリを、別の端末から利用するためのリモート操作ツール。READMEはRoot不要、追加VPN不要、専用サーバー不要と説明している。

## 依存関係

- READMEでは、被制御端末側のエンジンがAndroid shell権限で動作し、仮想画面の作成、ハードウェアによる画面エンコード、入力注入を行うと説明している。接続先の探索には内蔵Tailscaleを使う。被制御端末の権限付与方法として、無線デバッグ、ネットワークデバッグ、Shizuku、Rootを挙げている。

## 実行条件

- 被制御端末はAndroid 13以降。ControllerはAndroid 8以降、iOS/iPadOS 16以降、Windows x64、macOS、Linux x86_64またはaarch64に対応するとREADMEに記載。新版Android APKには64ビットAndroidシステムが必要。iOS版は自署インストールが必要で、Windows/macOSの自署インストーラーは警告が出る場合があり、macOS版はApple公証を受けていない。

対応言語: READMEは簡体字中国語、英語、日本語、韓国語、スペイン語、ドイツ語、フランス語、ヒンディー語、インドネシア語、ブラジルポルトガル語、ロシア語のREADME翻訳を掲載。これはREADMEの記述言語であり、アプリUIの対応言語を示すものではない。（出典: https://github.com/ybblab/DD-Remote）
日本語対応: README自体に日本語訳がある。アプリのUIや操作対象アプリの日本語対応はREADMEで確認できない。（出典: https://github.com/ybblab/DD-Remote）

## 最短手順

- GitHub Releasesから被制御端末用Hostと操作端末用Controllerを取得してインストールし、公式ガイドに沿って権限付与とペアリングを行う。初回接続時にアクセスパスワードを入力する。Android APKでは被制御端末にHost、操作端末にControllerを入れる。

## 変更履歴

- 2026-12-28: 初回登録

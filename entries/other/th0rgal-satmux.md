---
name: "satmux"
genre: "other"
url: "https://github.com/Th0rgal/satmux"
repo: "Th0rgal/satmux"
license: "MIT"
stars: 1104
language: "Python"
created: "2026-11-07"
updated: "2026-11-07"
forks: 54
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 22
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119712849421541624"]
fetched_at: "2026-11-24T00:36:46.238697+00:00"
---

# satmux

> 出典の確認日時: 2026-11-24 00:36 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- GEO衛星回線向けに、地上VMとの永続TCPキャリアを介してHTTP通信を中継するPython製ツールです。READMEによると、SOCKS5、HTTP CONNECT、HTTPリレーの入口を提供し、git／gh CLIの通信も経由できます。

## 目的・背景

- READMEは、機内Wi-Fiの443番ポート中継装置による接続切断、衛星回線での接続確立に伴う往復遅延、パケットロス時の帯域利用低下を課題として挙げています。作者はInmarsat GXでの測定結果として、一部の接続失敗の解消や応答時間短縮を報告しています。これはREADME内の作者報告で、独立した実測ではありません。README記載の限界は、衛星の物理的な遅延は残ること、圧縮済みデータは座席ごとの帯域上限を超えないこと、認証済み機内Wi-Fiセッションが必要なことです。

## 依存関係

- READMEによると、ソフトウェアはPython 3標準ライブラリのみで動作し、外部Python依存はありません。地上側にLinux VMとTCP 8444番ポートの開放が必要です。

## 実行条件

- READMEに記載された地上VMの条件はPython 3.9以上、TCP 8444番ポートです。クライアント側のmacOS設定手順も記載されています。対応する自然言語についてはREADMEに根拠がなく不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、クライアントでリポジトリを取得し、`openssl rand -hex 32`でPSKを生成します。`satmux.py`とPSKを地上VMへ転送してサーバーを起動し、クライアントを`--carriers 12`で起動した後、macOSでは`./bin/satmux-macos on <SERVER_IP>`を実行します。利用後は`./bin/satmux-macos off`で設定を戻し、VMを破棄します。

## 変更履歴

- 2026-12-05: 初回登録

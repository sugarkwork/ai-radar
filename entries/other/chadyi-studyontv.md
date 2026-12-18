---
name: "题了个题 · StudyOnTV"
genre: "other"
url: "https://github.com/chadyi/StudyOnTV"
repo: "chadyi/StudyOnTV"
license: "unknown"
stars: 2006
language: "Kotlin"
created: "2026-11-01"
updated: "2026-12-13"
forks: 452
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 32700
archived: false
flags: ["unverified"]
risk_notes: "READMEのバッジは「Personal Use Only」と示すが、ライセンス本文は確認できていないため、利用・再配布条件の詳細は不明。README記載の機能や対応条件は実機で独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/fhwofjow51260/status/2121940168542466158"]
fetched_at: "2026-12-18T23:16:50.212176+00:00"
---

# 题了个题 · StudyOnTV

## 出来ること

- 公式READMEによると、Android 5.0以降のテレビ・スマートフォン・タブレットで、学習問題への回答後に利用時間を解放する仕組みを提供する。TV版はリモコン操作、スマートフォン・タブレット版はタッチ・手書き・音声入力に対応すると説明されている。保護者は同一Wi-Fi内のブラウザーから問題集やルールを管理できる。これらはREADMEの記載であり、実機での動作確認ではない。

## 目的・背景

- READMEは「先学再看（学んでから見る）」を掲げ、学習を視聴時間の利用条件にするアプリとして説明している。利用効果や子どもの学習への影響は独立に確認されていない。

## 依存関係

- READMEの技術スタック欄では、Androidネイティブ実装はKotlin・第三者依存なし、学習画面はES5とCSS、ローカル保存はSQLiteと記載されている。

## 実行条件

- READMEではAndroid 5.0以降のスマートフォン、タブレット、テレビを対象としている。テレビへの導入は、開発者向けオプションとネットワークデバッグを有効にし、同一Wi-Fi上で保護者用Androidアプリから無線インストールする方法、またはUSB・PC経由のADBを案内している。iPhoneやPCからは、端末が表示するLANアドレスをブラウザーで開いて管理できる。メーカー固有のバックグラウンド制限などは実機確認が必要とREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEには日本語版へのリンクがある。これはREADMEの言語版の存在を示すが、問題入力や音声機能の日本語対応を確認する根拠にはならない。（出典: https://github.com/chadyi/StudyOnTV）

## 最短手順

- 子どものAndroidスマートフォン・タブレットには対応APKをインストールする。テレビ・ボックスでは、READMEの案内に従って開発者向けオプションとネットワークデバッグを有効にし、同じWi-Fi上の保護者用Androidアプリから導入するか、USBまたはPCのADBでインストールする。初回起動時に管理パスワードを設定する。管理画面は同じWi-Fiから端末のQRコードを読み取るか、ブラウザーで `http://<端末IP>:8099/admin/` を開く。

## 変更履歴

- 2026-12-18: 初回登録
